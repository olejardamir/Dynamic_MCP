////////////////////////////////////////////////////////////
// MCP + Dynamic Tool Catalog + Orchestrator
// Production-Style Systems Design Pseudocode
////////////////////////////////////////////////////////////


//////////////////////////////
// 1. CORE DATA STRUCTURES
//////////////////////////////

TYPE ToolMetadata:
    tool_id: string
    stable_name: string
    display_title: string?
    function_name: string
    parameters: list of ParameterDefinition
    input_schema: Schema
    output_schema: Schema
    description: string
    usage_examples: list of Example
    availability_state: enum { ACTIVE, DISABLED, DEGRADED, MAINTENANCE, UNAVAILABLE }
    permissions: PermissionPolicy
    classification: ClassificationMetadata
    safety_hints: SafetyHints
    version_info: VersionInfo
    execution_hints: ExecutionHints
    backend_mapping: BackendMapping
    error_contract: ErrorContract
    fallback_strategy: FallbackStrategy
    health_status: HealthMetadata
    ownership: OwnershipMetadata
    cost_quota: CostQuotaMetadata
    audit_observability: AuditMetadata
    lifecycle: LifecycleMetadata
    internal_pseudocode: string?
    internal_math_logic: string?

TYPE ParameterDefinition:
    name: string
    type: string
    required: boolean
    order: integer?
    allowed_values: list?
    default_value: any?

TYPE RequestContext:
    request_id: string
    user_id: string
    tenant_id: string
    user_roles: list of string
    workflow_id: string
    environment: string
    user_query: string
    input_payload: object
    trace_id: string
    latency_budget_ms: integer
    token_budget: integer
    max_tools_for_llm: integer
    allow_async: boolean

TYPE CandidateTool:
    tool: ToolMetadata
    score_rule: float
    score_lexical: float
    score_semantic: float
    score_reranker: float
    final_score: float

TYPE LLMToolSelection:
    selected_tool_id: string
    selected_function_name: string
    arguments: object
    confidence: float?
    reasoning_summary: string?

TYPE ValidationResult:
    is_valid: boolean
    errors: list of string
    retryable: boolean

TYPE ExecutionResult:
    status: enum { SUCCESS, FAILED, ACCEPTED, RUNNING }
    request_id: string
    job_id: string?
    output: object?
    error: object?


//////////////////////////////
// 2. ENTRY FLOW
//////////////////////////////

FUNCTION HandleUserRequest(http_request):
    request_context = BuildRequestContext(http_request)

    AuthenticateAndAuthorizeAtApiLayer(request_context)
    ApplyRateLimitsAndPolicies(request_context)

    RETURN RouteToRegionalOrchestrator(request_context)


FUNCTION RouteToRegionalOrchestrator(request_context):
    region = SelectBestRegionUsingRoute53AndCloudFront(request_context)
    target = ResolveRegionalAlbTarget(region)

    RETURN SendToOrchestratorApi(target, request_context)


//////////////////////////////
// 3. ORCHESTRATOR MAIN FLOW
//////////////////////////////

FUNCTION OrchestratorApi(request_context):
    LogInboundRequest(request_context)
    EnsureTraceIdExists(request_context)
    PersistInitialRequestState(request_context)

    permission_result = CheckRequestLevelPermissions(request_context)
    IF permission_result == DENIED:
        RETURN ErrorResponse("Request not allowed", code="REQUEST_PERMISSION_DENIED")

    tool_catalog = GetAvailableToolsFromMCP(request_context)

    filtered_candidates = FilterAndRankTools(request_context, tool_catalog)

    IF filtered_candidates IS EMPTY:
        RETURN SafeNoToolResponse(request_context)

    shortlisted_tools = TrimCandidatesForLLM(
        filtered_candidates,
        request_context.max_tools_for_llm,
        request_context.token_budget
    )

    llm_selection = AskLLMToSelectTool(request_context, shortlisted_tools)

    validation = ValidateLlmSelection(request_context, llm_selection, shortlisted_tools)

    IF validation.is_valid == FALSE:
        RETURN HandleInvalidSelection(request_context, llm_selection, validation, shortlisted_tools)

    execution_mode = DecideExecutionMode(llm_selection, shortlisted_tools, request_context)

    IF execution_mode == "SYNC":
        execution_result = ExecuteSynchronously(request_context, llm_selection)
        PersistFinalState(request_context, execution_result)
        RETURN BuildUserResponse(execution_result)

    IF execution_mode == "ASYNC":
        execution_result = ExecuteAsynchronously(request_context, llm_selection)
        PersistAcceptedState(request_context, execution_result)
        RETURN BuildAsyncAcceptedResponse(execution_result)


//////////////////////////////
// 4. MCP TOOL DISCOVERY
//////////////////////////////

FUNCTION GetAvailableToolsFromMCP(request_context):
    raw_tools = MCP.ListTools(
        user_id = request_context.user_id,
        tenant_id = request_context.tenant_id,
        workflow_id = request_context.workflow_id,
        environment = request_context.environment
    )

    normalized_tools = []

    FOR each raw_tool IN raw_tools:
        tool = NormalizeToolMetadata(raw_tool)

        IF tool.lifecycle.status == "SCHEDULED_FOR_REMOVAL" AND HasReplacement(tool):
            tool = MarkWithReplacementHint(tool)

        normalized_tools.APPEND(tool)

    RETURN normalized_tools


//////////////////////////////
// 5. TOOL FILTERING AND RANKING
//////////////////////////////

FUNCTION FilterAndRankTools(request_context, tool_catalog):
    ////////////////////////////////////////////////////////////
    // Stage 1: Deterministic rules
    ////////////////////////////////////////////////////////////
    stage1 = []

    FOR each tool IN tool_catalog:
        IF NOT IsToolEnabled(tool):
            CONTINUE

        IF NOT IsToolHealthyEnough(tool):
            CONTINUE

        IF NOT IsToolAllowedForUser(tool, request_context.user_roles, request_context.tenant_id):
            CONTINUE

        IF NOT IsToolAllowedForWorkflow(tool, request_context.workflow_id):
            CONTINUE

        IF NOT IsToolAllowedInEnvironment(tool, request_context.environment):
            CONTINUE

        IF ViolatesSafetyPolicy(tool, request_context):
            CONTINUE

        candidate = CandidateTool(
            tool = tool,
            score_rule = ComputeRuleScore(tool, request_context),
            score_lexical = 0,
            score_semantic = 0,
            score_reranker = 0,
            final_score = 0
        )

        stage1.APPEND(candidate)

    IF COUNT(stage1) <= request_context.max_tools_for_llm:
        RETURN FinalizeScores(stage1)

    ////////////////////////////////////////////////////////////
    // Optional Stage 1.5: domain / intent classifier
    ////////////////////////////////////////////////////////////
    domain_prediction = PredictIntentOrDomain(request_context.user_query)

    stage1_5 = []
    FOR each candidate IN stage1:
        IF MatchesPredictedDomain(candidate.tool, domain_prediction):
            stage1_5.APPEND(candidate)

    IF stage1_5 IS NOT EMPTY:
        stage2_input = stage1_5
    ELSE:
        stage2_input = stage1

    IF COUNT(stage2_input) <= request_context.max_tools_for_llm:
        RETURN FinalizeScores(stage2_input)

    ////////////////////////////////////////////////////////////
    // Stage 2: lexical narrowing (keyword + BM25)
    ////////////////////////////////////////////////////////////
    lexical_docs = BuildToolDocuments(stage2_input)

    bm25_results = BM25Search(
        query = request_context.user_query,
        documents = lexical_docs,
        top_k = 100
    )

    stage2 = MergeLexicalScores(stage2_input, bm25_results)

    stage2 = KeepTopK(stage2, 50)

    IF COUNT(stage2) <= request_context.max_tools_for_llm:
        RETURN FinalizeScores(stage2)

    ////////////////////////////////////////////////////////////
    // Stage 3: semantic retrieval (embeddings + ANN)
    ////////////////////////////////////////////////////////////
    request_vector = EmbedText(request_context.user_query)
    tool_vectors = GetOrBuildToolEmbeddings(stage2)

    semantic_results = ApproxNearestNeighborSearch(
        query_vector = request_vector,
        candidate_vectors = tool_vectors,
        top_k = 30
    )

    stage3 = MergeSemanticScores(stage2, semantic_results)
    stage3 = KeepTopK(stage3, 20)

    IF COUNT(stage3) <= request_context.max_tools_for_llm:
        RETURN FinalizeScores(stage3)

    ////////////////////////////////////////////////////////////
    // Stage 4: cross-encoder reranker
    ////////////////////////////////////////////////////////////
    reranked = []

    FOR each candidate IN stage3:
        score = CrossEncoderScore(
            request_text = request_context.user_query,
            tool_text = BuildRerankerText(candidate.tool)
        )
        candidate.score_reranker = score
        reranked.APPEND(candidate)

    reranked = ComputeFinalWeightedScores(reranked)
    reranked = SortDescendingByFinalScore(reranked)
    reranked = KeepTopK(reranked, request_context.max_tools_for_llm)

    RETURN reranked


//////////////////////////////
// 6. LLM TOOL DECISION
//////////////////////////////

FUNCTION AskLLMToSelectTool(request_context, shortlisted_tools):
    llm_prompt = BuildToolSelectionPrompt(
        user_query = request_context.user_query,
        user_payload = request_context.input_payload,
        candidate_tools = shortlisted_tools,
        rules = [
            "Choose only one tool unless multi-tool is explicitly supported",
            "Return structured arguments only",
            "Do not invent parameters",
            "Respect schemas and limits",
            "Prefer safer read-only tool when ambiguity exists"
        ]
    )

    llm_output = LLM.GenerateStructuredOutput(llm_prompt)

    RETURN ParseLlmToolSelection(llm_output)


//////////////////////////////
// 7. VALIDATION OF LLM OUTPUT
//////////////////////////////

FUNCTION ValidateLlmSelection(request_context, llm_selection, shortlisted_tools):
    errors = []

    selected_tool = FindToolById(shortlisted_tools, llm_selection.selected_tool_id)

    IF selected_tool IS NULL:
        errors.APPEND("Selected tool not in approved shortlist")
        RETURN ValidationResult(FALSE, errors, retryable=TRUE)

    IF NOT IsToolEnabled(selected_tool.tool):
        errors.APPEND("Tool currently disabled")

    IF NOT IsToolHealthyEnough(selected_tool.tool):
        errors.APPEND("Tool currently unhealthy")

    IF NOT IsToolAllowedForUser(selected_tool.tool, request_context.user_roles, request_context.tenant_id):
        errors.APPEND("Tool not allowed for this user or tenant")

    IF NOT IsToolAllowedForWorkflow(selected_tool.tool, request_context.workflow_id):
        errors.APPEND("Tool not allowed for this workflow")

    schema_validation = ValidateAgainstSchema(
        data = llm_selection.arguments,
        schema = selected_tool.tool.input_schema
    )

    IF schema_validation.is_valid == FALSE:
        errors.APPEND_LIST(schema_validation.errors)

    limit_validation = CheckArgumentLimits(selected_tool.tool, llm_selection.arguments)
    IF limit_validation.is_valid == FALSE:
        errors.APPEND_LIST(limit_validation.errors)

    safety_validation = CheckSafetyAndSideEffects(
        tool = selected_tool.tool,
        args = llm_selection.arguments,
        request_context = request_context
    )
    IF safety_validation.is_valid == FALSE:
        errors.APPEND_LIST(safety_validation.errors)

    IF errors IS EMPTY:
        RETURN ValidationResult(TRUE, [], retryable=FALSE)

    retryable = DetermineIfRetryable(errors, selected_tool.tool.error_contract)
    RETURN ValidationResult(FALSE, errors, retryable)


//////////////////////////////
// 8. INVALID SELECTION HANDLING
//////////////////////////////

FUNCTION HandleInvalidSelection(request_context, llm_selection, validation, shortlisted_tools):
    LogValidationFailure(request_context.request_id, validation.errors)

    selected_tool = FindToolById(shortlisted_tools, llm_selection.selected_tool_id)

    IF validation.retryable == TRUE:
        retry_prompt = BuildRetryPromptWithValidationErrors(
            user_query = request_context.user_query,
            original_selection = llm_selection,
            allowed_tools = shortlisted_tools,
            validation_errors = validation.errors
        )

        retry_output = LLM.GenerateStructuredOutput(retry_prompt)
        retry_selection = ParseLlmToolSelection(retry_output)

        retry_validation = ValidateLlmSelection(request_context, retry_selection, shortlisted_tools)

        IF retry_validation.is_valid == TRUE:
            execution_mode = DecideExecutionMode(retry_selection, shortlisted_tools, request_context)

            IF execution_mode == "SYNC":
                result = ExecuteSynchronously(request_context, retry_selection)
                RETURN BuildUserResponse(result)

            IF execution_mode == "ASYNC":
                result = ExecuteAsynchronously(request_context, retry_selection)
                RETURN BuildAsyncAcceptedResponse(result)

    fallback_result = TryFallbackStrategy(request_context, selected_tool, validation)

    IF fallback_result IS NOT NULL:
        RETURN BuildUserResponse(fallback_result)

    RETURN ErrorResponse(
        message = "No safe valid tool selection could be executed",
        code = "TOOL_SELECTION_VALIDATION_FAILED",
        details = validation.errors
    )


//////////////////////////////
// 9. EXECUTION MODE DECISION
//////////////////////////////

FUNCTION DecideExecutionMode(llm_selection, shortlisted_tools, request_context):
    selected_tool = FindToolById(shortlisted_tools, llm_selection.selected_tool_id)

    IF selected_tool.tool.execution_hints.mode == "ASYNCHRONOUS":
        RETURN "ASYNC"

    IF selected_tool.tool.execution_hints.expected_timeout_ms > request_context.latency_budget_ms:
        RETURN "ASYNC"

    IF selected_tool.tool.execution_hints.runtime_profile == "HEAVY":
        RETURN "ASYNC"

    IF request_context.allow_async == FALSE:
        RETURN "SYNC"

    RETURN "SYNC"


//////////////////////////////
// 10. SYNCHRONOUS EXECUTION
//////////////////////////////

FUNCTION ExecuteSynchronously(request_context, llm_selection):
    backend_target = ResolveBackendTarget(llm_selection.selected_tool_id)

    execution_request = BuildExecutionRequest(
        request_id = request_context.request_id,
        trace_id = request_context.trace_id,
        tool_id = llm_selection.selected_tool_id,
        function_name = llm_selection.selected_function_name,
        arguments = llm_selection.arguments
    )

    response = CallBackendDirectly(backend_target, execution_request)

    normalized_output = ValidateAndNormalizeToolOutput(
        tool_id = llm_selection.selected_tool_id,
        raw_output = response
    )

    RETURN ExecutionResult(
        status = SUCCESS,
        request_id = request_context.request_id,
        output = normalized_output
    )


//////////////////////////////
// 11. ASYNCHRONOUS EXECUTION
//////////////////////////////

FUNCTION ExecuteAsynchronously(request_context, llm_selection):
    job_message = BuildAsyncJobMessage(
        request_id = request_context.request_id,
        trace_id = request_context.trace_id,
        user_id = request_context.user_id,
        tenant_id = request_context.tenant_id,
        tool_id = llm_selection.selected_tool_id,
        function_name = llm_selection.selected_function_name,
        arguments = llm_selection.arguments
    )

    queue_result = SQS.Enqueue(job_message)

    PersistJobState(
        request_id = request_context.request_id,
        queue_message_id = queue_result.message_id,
        status = "ACCEPTED"
    )

    RETURN ExecutionResult(
        status = ACCEPTED,
        request_id = request_context.request_id,
        job_id = queue_result.message_id
    )


//////////////////////////////
// 12. WORKER / DISPATCHER FLOW
//////////////////////////////

FUNCTION WorkerLoop():
    WHILE TRUE:
        message = SQS.ReceiveNextVisibleMessage()

        IF message IS NULL:
            CONTINUE

        TRY:
            IF AlreadyProcessed(message.request_id):
                AckMessage(message)
                CONTINUE

            MarkJobRunning(message.request_id)

            backend_target = ResolveBackendTarget(message.tool_id)

            IF RequiresKubernetesJob(message.tool_id):
                k8s_job_spec = BuildKubernetesJobSpec(message)
                submit_result = SubmitJobToKubernetes(k8s_job_spec)
                TrackKubernetesJob(message.request_id, submit_result.job_name)
            ELSE:
                direct_result = CallBackendDirectly(backend_target, message)

            final_output = WaitForExecutionCompletionIfNeeded(message, backend_target)

            normalized_output = ValidateAndNormalizeToolOutput(
                tool_id = message.tool_id,
                raw_output = final_output
            )

            PersistJobSuccess(message.request_id, normalized_output)
            AckMessage(message)

        CATCH retryable_error:
            retry_decision = ShouldRetry(retryable_error, message)
            IF retry_decision == TRUE:
                RequeueWithBackoff(message)
            ELSE:
                PersistJobFailure(message.request_id, retryable_error)
                SendToDeadLetterQueue(message)

        CATCH fatal_error:
            PersistJobFailure(message.request_id, fatal_error)
            SendToDeadLetterQueue(message)


//////////////////////////////
// 13. KUBERNETES EXECUTION
//////////////////////////////

FUNCTION SubmitJobToKubernetes(k8s_job_spec):
    // Orchestrator never exposes pods, nodes, or images to the LLM
    // LLM selects business tool only; backend maps tool to infrastructure

    cluster = SelectCluster(k8s_job_spec.environment, k8s_job_spec.runtime_profile)
    namespace = ResolveNamespace(k8s_job_spec)
    node_pool = ResolveWorkerClass(k8s_job_spec)

    RETURN Kubernetes.CreateJob(
        cluster = cluster,
        namespace = namespace,
        node_pool = node_pool,
        spec = k8s_job_spec
    )


//////////////////////////////
// 14. DYNAMIC TOOL REGISTRY UPDATE AGENT
//////////////////////////////

FUNCTION ToolRegistryUpdateAgent():
    WHILE TRUE:
        sources = DiscoverToolSources()

        FOR each source IN sources:
            raw_definitions = ReadToolDefinitionsFromSource(source)

            FOR each raw_definition IN raw_definitions:
                enriched_tool = BuildToolMetadataFromSource(raw_definition)

                IF MissingRequiredMetadata(enriched_tool):
                    enriched_tool = UseAIToCompleteMetadata(enriched_tool)

                validation = ValidateToolMetadata(enriched_tool)

                IF validation.is_valid == TRUE:
                    UpsertToolIntoRegistry(enriched_tool)
                    RefreshSearchIndexes(enriched_tool)
                    RefreshEmbeddingIndex(enriched_tool)
                ELSE:
                    LogToolRegistryValidationFailure(source, raw_definition, validation.errors)

        MarkRemovedToolsAsDeprecatedIfMissingFromSources()
        RecomputeToolHealthSnapshots()
        SleepForConfiguredRefreshInterval()


FUNCTION BuildToolMetadataFromSource(raw_definition):
    tool = ParseRawDefinition(raw_definition)

    tool.tool_id = ResolveStableToolId(tool)
    tool.description = NormalizeDescription(tool.description)
    tool.input_schema = InferOrParseInputSchema(tool)
    tool.output_schema = InferOrParseOutputSchema(tool)
    tool.classification = BuildClassificationMetadata(tool)
    tool.safety_hints = InferSafetyHints(tool)
    tool.backend_mapping = ResolveBackendMapping(tool)
    tool.version_info = ResolveVersionInfo(tool)
    tool.lifecycle = ResolveLifecycleMetadata(tool)

    RETURN tool


//////////////////////////////
// 15. FALLBACK STRATEGY
//////////////////////////////

FUNCTION TryFallbackStrategy(request_context, selected_tool, validation):
    IF selected_tool IS NULL:
        RETURN NULL

    fallback = selected_tool.tool.fallback_strategy

    IF fallback IS NULL:
        RETURN NULL

    IF fallback.type == "RETRY_SAME_TOOL" AND validation.retryable == TRUE:
        RETURN RetrySelectedToolWithSafeDefaults(request_context, selected_tool.tool)

    IF fallback.type == "USE_FALLBACK_TOOL":
        fallback_tool = ResolveFallbackTool(fallback.fallback_tool_id)
        IF fallback_tool IS NOT NULL AND IsFallbackToolUsable(fallback_tool, request_context):
            safe_args = BuildSafeFallbackArguments(request_context, fallback_tool)
            RETURN ExecuteFallbackToolSynchronously(request_context, fallback_tool, safe_args)

    IF fallback.type == "SAFE_DEFAULT_RESPONSE":
        RETURN BuildSafeDefaultExecutionResult(request_context, fallback.safe_default_response)

    RETURN NULL


//////////////////////////////
// 16. RESPONSE BUILDING
//////////////////////////////

FUNCTION BuildUserResponse(execution_result):
    RETURN {
        "request_id": execution_result.request_id,
        "status": execution_result.status,
        "result": execution_result.output,
        "error": execution_result.error
    }

FUNCTION BuildAsyncAcceptedResponse(execution_result):
    RETURN {
        "request_id": execution_result.request_id,
        "status": "ACCEPTED",
        "job_id": execution_result.job_id,
        "message": "Job accepted for asynchronous execution"
    }

FUNCTION SafeNoToolResponse(request_context):
    RETURN {
        "request_id": request_context.request_id,
        "status": "NO_MATCH",
        "message": "No relevant and allowed tool was found for this request"
    }


//////////////////////////////
// 17. SUPPORTING PRINCIPLES
//////////////////////////////

RULES:
    1. LLM never directly controls infrastructure.
    2. MCP returns dynamic tool metadata, not raw infrastructure targets.
    3. Orchestrator is always the gatekeeper.
    4. Validation always happens after LLM choice and before execution.
    5. Tool filtering is multi-stage and stops early when the list is small enough.
    6. Async execution must use durable queues, request IDs, retries, and idempotency.
    7. Kubernetes is an execution backend, not an LLM-visible tool layer.
    8. Dynamic tool registry must be continuously updated and indexed.


//////////////////////////////
// 18. END-TO-END FLOW SUMMARY
//////////////////////////////

FUNCTION EndToEndFlowSummary():
    user_request
        -> Route53 / CloudFront
        -> API Gateway
        -> ALB
        -> Orchestrator
        -> MCP tool discovery
        -> deterministic filtering
        -> optional classifier
        -> BM25 narrowing
        -> embedding retrieval
        -> cross-encoder reranking
        -> shortlist to LLM
        -> LLM tool selection
        -> orchestrator validation
        -> sync backend OR SQS
        -> worker / dispatcher
        -> Kubernetes or service execution
        -> orchestrator response
        -> user


//////////////////////////////
// 19. COMPACT VERSION
//////////////////////////////

FUNCTION Main():
    request = ReceiveRequest()
    context = BuildRequestContext(request)

    tools = GetAvailableToolsFromMCP(context)
    candidates = FilterAndRankTools(context, tools)

    shortlist = TrimCandidatesForLLM(candidates, max_tools=context.max_tools_for_llm)

    selection = AskLLMToSelectTool(context, shortlist)
    validation = ValidateLlmSelection(context, selection, shortlist)

    IF validation.is_valid == FALSE:
        RETURN HandleInvalidSelection(context, selection, validation, shortlist)

    mode = DecideExecutionMode(selection, shortlist, context)

    IF mode == "SYNC":
        RETURN ExecuteSynchronously(context, selection)

    ELSE:
        RETURN ExecuteAsynchronously(context, selection)
