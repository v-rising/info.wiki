Type: UpdateFlowEventsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	System.Void OnCreate()
		Unity.Entities.EntityQuery _Query = this._Query

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.World world = base.World

		Unity.Core.TimeData time = world.Time
		System.Single deltaTime = time.DeltaTime

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.LocalControlled>()

		if (boolean != False)

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		else
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.CanFly>(entityManager, local3, local2) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean2 == False)
            goto INSN_181DCE0A5
        endif

		System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit(local2) //(ModifiableBool e)

		INSN_181DCE0A5:

		[instruction error - managed method being called is null]

		if (boolean3 == False)
            goto INSN_181DCE0E9
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()

		INSN_181DCE0E9:
		ulong local25 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.World world2 = base.World

		Unity.Core.TimeData time2 = world2.Time
		ulong local31 = 0

		System.Int32 frameCount = UnityEngine.Time.frameCount

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>UpdateFlowEvents_entityQuery = this.<>UpdateFlowEvents_entityQuery
		ulong local40 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_181DCE1A7
        endif
		 += 8

		INSN_181DCE1A7:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>UpdateFlowEvents_profilerMarker = this.<>UpdateFlowEvents_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant34 != 0)
            goto INSN_181DCE24F
        endif

		.WriteToDisplayClass()

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		[instruction error - managed method being called is null]

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_181DCE24F:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	static System.Boolean ValidatePlaybackSpeed(Stunlock.Sequencer.InputData& input, System.Int32 eventCount)
		ulong local2 = 0

		if (eventCount > 0)
		    System.Int32 0 = 0

		    if (local2 == 0)
		    endif
            
		    local2 += 1
		endif
        
		System.Int64 local4 = 1
		return local4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	static System.Void SetPlaybackSpeedRecursive(System.Int32 nodeIndex, Stunlock.Sequencer.InputData& input, System.Single playbackSpeed)

		Stunlock.Sequencer.SequenceBlob value = .Value

		Stunlock.Sequencer.NodeMetaData item = .Item

		if (constant11 == 0)

		    Stunlock.Sequencer.SequenceBlob value2 = .Value

		    Stunlock.Sequencer.FlowEventBlob item2 = .Item

		    if (item2.SpeedMode != constant17)
		        Stunlock.Sequencer.Blackboard blackboard = input.Blackboard

		        System.Single single = item2.Read<System.Single>(blackboard) //(Blackboard blackboard)
		    else
		    endif
            
		    ulong local10 = 0
		    playbackSpeed = local7

		    if (local10 >= item2.ChildCount)
                goto INSN_181DCE37E
            endif
		    System.UInt16 childStartIndex = item2.ChildStartIndex
		    childStartIndex += local10

		    ProjectM.Sequencer.UpdateFlowEventsSystem.SetPlaybackSpeedRecursive(childStartIndex, input, playbackSpeed) //(Int32 nodeIndex, InputData& input, Single playbackSpeed)
		    System.UInt16 childCount = item2.ChildCount
		    local10 += 1
		endif
        
		 += nodeIndex
		item. = playbackSpeed
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	static ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult StartNodeRecursive(Stunlock.Sequencer.EventStruct& eventState, System.Int32 nodeIndex, Stunlock.Sequencer.InputData& input, System.Single startOffset)
		ulong local4 = 0
		Stunlock.Sequencer.EventStateEnum state = eventState.State

		Unity.Assertions.Assert.AreEqual<Stunlock.Sequencer.EventStateEnum>(local4, state) //(T expected, T actual)

		Stunlock.Sequencer.SequenceBlob value = .Value

		Stunlock.Sequencer.NodeMetaData item = .Item
		ulong local8 = 0
		System.Int32 0x10000 = 1

		if (constant13 != 0)

		    if (eventState.IsInfiniteDuration == local8)

		        System.Single scaledDuration = eventState.GetScaledDuration()

		        if (eventState.IsInfiniteDuration == local8)
		            System.Int32 2 = 2
		        else

		            Stunlock.Sequencer.SequenceBlob value2 = .Value

		            Stunlock.Sequencer.FlowEventBlob item2 = .Item
		            Stunlock.Sequencer.ConditionsEvaluationMode conditionsEvaluationMode = item2.ConditionsEvaluationMode

		            System.Boolean boolean = Stunlock.Sequencer.FlowConditionFunctions.EvaluateConditions()

		            if (boolean == False)
		                System.Int32 2 = 2

		                ProjectM.Sequencer.UpdateFlowEventsSystem.SetStateRecursive(nodeIndex, input, 2) //(Int32 nodeIndex, InputData& input, EventStateEnum state)
		                System.Int64 local18 = 2
		                eventState.State = local18
		                return local8
		            endif
                    
		            Stunlock.Sequencer.FlowTypeEnum flowType = item2.FlowType

		            if (flowType == constant29)
                        goto INSN_181DCE758
                    endif
		            flowType -= 0x10000

		            if (flowType == constant29)
                        goto INSN_181DCE6B9
                    endif

		            if (flowType != 0x10000)
                        goto INSN_181DCE853
                    endif
		            System.UInt16 childCount = item2.ChildCount
		            System.UInt16 childStartIndex = item2.ChildStartIndex
		            ulong local23 = 0

		            System.Int32 int32 = UnityEngine.Random.Range(local23, childCount) //(Int32 minInclusive, Int32 maxExclusive)
		            childStartIndex += int32

		            Stunlock.Sequencer.EventStruct eventStruct = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Stunlock.Sequencer.EventStruct>(local23) //(Void* ptr)

		            ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult startResult = ProjectM.Sequencer.UpdateFlowEventsSystem.StartNodeRecursive(eventStruct, childStartIndex, input, startOffset) //(EventStruct& eventState, Int32 nodeIndex, InputData& input, Single startOffset)
		            System.Int32 local27 = startResult.value__

		            if (startResult == 2)
                        goto INSN_181DCE7F2
                    endif

		            if (startResult == 0x10000)
                        goto INSN_181DCE7F2
                    endif

		            INSN_181DCE6B9:

		            if (local8 < item2.ChildCount)
		                System.UInt16 childStartIndex2 = item2.ChildStartIndex
		                childStartIndex2 += local8

		                Stunlock.Sequencer.EventStruct eventStruct2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Stunlock.Sequencer.EventStruct>()
		                System.Boolean local30 = eventStruct2.State == 1

		                Unity.Assertions.Assert.IsFalse(local30) //(Boolean condition)

		                if (eventStruct2.State != local8)
                            goto INSN_181DCE72E
                        endif

		                ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult startResult2 = ProjectM.Sequencer.UpdateFlowEventsSystem.StartNodeRecursive(eventStruct2, childStartIndex2, input, startOffset) //(EventStruct& eventState, Int32 nodeIndex, InputData& input, Single startOffset)

		                if (startResult2 == 1)
                            goto INSN_181DCE74A
                        endif

		                INSN_181DCE72E:
		                System.UInt16 childCount2 = item2.ChildCount
		                local8 += 1

		                if (local8 == 0)

		                    INSN_181DCE74A:
		                endif
                        

		                INSN_181DCE758:

		                if (local8 < )
		                    nodeIndex += local8

		                    Stunlock.Sequencer.EventStruct eventStruct3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Stunlock.Sequencer.EventStruct>()
		                    System.Boolean local38 = eventStruct3.State == 1

		                    Unity.Assertions.Assert.IsFalse(local38) //(Boolean condition)

		                    ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult startResult3 = ProjectM.Sequencer.UpdateFlowEventsSystem.StartNodeRecursive(eventStruct3, nodeIndex, input, startOffset) //(EventStruct& eventState, Int32 nodeIndex, InputData& input, Single startOffset)

		                    if (startResult3 == 0)
                                goto INSN_181DCE7C9
                            endif

		                    if (startResult3 == 0)
                                goto INSN_181DCE80F
                            endif

		                    if (startResult3 != 1)
                                goto INSN_181DCE81A
                            endif
		                    ulong local41 = 0

		                    INSN_181DCE7C9:
		                    local8 += 1

		                    if (local41 == 0)
		                        System.Boolean local42 = local36 != 0
		                        local42 += 1
		                    endif
                            
		                    System.Single currentTime = input.CurrentTime
		                    eventState.NodeTime = startOffset
		                    eventState.StartTime = currentTime
		                    eventState.StartedThisFrame = True
		                    eventState.LastFrameRun = local8

		                    INSN_181DCE80F:
		                    ulong local45 = 0

		                    INSN_181DCE81A:
		                    System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		                    argumentOutOfRangeException..ctor()

		                    INSN_181DCE853:
		                    System.ArgumentOutOfRangeException argumentOutOfRangeException2 = new System.ArgumentOutOfRangeException()

		                    argumentOutOfRangeException2..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	static System.Void SetStateRecursive(System.Int32 nodeIndex, Stunlock.Sequencer.InputData& input, Stunlock.Sequencer.EventStateEnum state)
		System.Int32 local3 = state.value__

		Stunlock.Sequencer.SequenceBlob value = .Value

		Stunlock.Sequencer.NodeMetaData item = .Item

		if (constant12 == 0)

		    Stunlock.Sequencer.SequenceBlob value2 = .Value

		    Stunlock.Sequencer.FlowEventBlob item2 = .Item
		    ulong local8 = 0

		    if (local8 < item2.ChildCount)
		        System.UInt16 childStartIndex = item2.ChildStartIndex
		        childStartIndex += local8

		        ProjectM.Sequencer.UpdateFlowEventsSystem.SetStateRecursive()
		        System.UInt16 childCount = item2.ChildCount
		        local8 += 1
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	static System.Boolean UpdateNodeRecursive(Stunlock.Sequencer.EventStruct& eventState, System.Int32 nodeIndex, Stunlock.Sequencer.InputData& input, System.Single deltaTime)

		if (eventState.StartedThisFrame == False)
		    Stunlock.Sequencer.EventStateEnum state = eventState.State

		    if (state != 0)

		        if (state != 0)

		            if (state == 1)
		            else
		                eventState.NodeTime = deltaTime

		                Stunlock.Sequencer.SequenceBlob value = .Value

		                Stunlock.Sequencer.NodeMetaData item = .Item
		                System.Int64 local7 = 1

		                if (constant14 != 0)

		                    if (eventState.IsInfiniteDuration == False)
		                        System.Single nodeTime = eventState.NodeTime

		                        System.Single scaledDuration = eventState.GetScaledDuration()

		                        if (scaledDuration <= nodeTime)
                                    goto INSN_181DCEDD7
                                endif
		                    endif
                            
		                else

		                    Stunlock.Sequencer.SequenceBlob value2 = .Value

		                    Stunlock.Sequencer.FlowEventBlob item2 = .Item
		                    Stunlock.Sequencer.FlowTypeEnum flowType = item2.FlowType

		                    if (flowType != constant22)

		                        if (flowType != constant22)

		                            if (flowType != constant22)
                                        goto INSN_181DCEE74
                                    endif
		                            System.UInt16 childCount = item2.ChildCount
		                            System.Boolean local16 = childCount == constant23
		                            ulong local17 = 0

		                            if (local17 >= childCount)
                                        goto INSN_181DCED8B
                                    endif
		                            System.UInt16 childStartIndex = item2.ChildStartIndex
		                            childStartIndex += local17
		                            childCount = childStartIndex

		                            Stunlock.Sequencer.EventStruct eventStruct = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Stunlock.Sequencer.EventStruct>()

		                            if (eventStruct.State == 1)

		                                System.Boolean boolean = ProjectM.Sequencer.UpdateFlowEventsSystem.UpdateNodeRecursive(eventStruct, childStartIndex, input, deltaTime) //(EventStruct& eventState, Int32 nodeIndex, InputData& input, Single deltaTime)
		                                local16 = boolean
		                            endif
                                    
		                            System.UInt16 childCount2 = item2.ChildCount
		                            local17 += 1
		                        else
		                            ulong local22 = 0

		                            if (local22 >= item2.ChildCount)
                                        goto INSN_181DCED90
                                    endif
		                            System.UInt16 childStartIndex2 = item2.ChildStartIndex
		                            childStartIndex2 += local22

		                            Stunlock.Sequencer.EventStruct eventStruct2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Stunlock.Sequencer.EventStruct>()

		                            if (constant31 == 0)
		                                ulong local25 = 0

		                                ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult startResult = ProjectM.Sequencer.UpdateFlowEventsSystem.StartNodeRecursive(eventStruct2, childStartIndex2, input, local25) //(EventStruct& eventState, Int32 nodeIndex, InputData& input, Single startOffset)
		                            else

		                                if (constant31 != 2)
		                                endif
                                        

		                                System.Boolean boolean2 = ProjectM.Sequencer.UpdateFlowEventsSystem.UpdateNodeRecursive(eventStruct2, childStartIndex2, input, deltaTime) //(EventStruct& eventState, Int32 nodeIndex, InputData& input, Single deltaTime)

		                                if (boolean2 != False)
		                                endif
                                        
		                                System.UInt16 childCount3 = item2.ChildCount
		                                local22 += 1
		                            else
		                                ulong local29 = 0

		                                if (local29 < item2.ChildCount)
		                                    System.UInt16 childStartIndex3 = item2.ChildStartIndex
		                                    childStartIndex3 += local29

		                                    Stunlock.Sequencer.EventStruct eventStruct3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Stunlock.Sequencer.EventStruct>()
		                                    Stunlock.Sequencer.EventStateEnum state2 = eventStruct3.State

		                                    if (state2 == 0)
		                                        ulong local33 = 0

		                                        ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult startResult2 = ProjectM.Sequencer.UpdateFlowEventsSystem.StartNodeRecursive(eventStruct3, childStartIndex3, input, local33) //(EventStruct& eventState, Int32 nodeIndex, InputData& input, Single startOffset)
		                                    else

		                                        if (state2 != 2)
		                                        endif
                                                

		                                        System.Boolean boolean3 = ProjectM.Sequencer.UpdateFlowEventsSystem.UpdateNodeRecursive(eventStruct3, childStartIndex3, input, deltaTime) //(EventStruct& eventState, Int32 nodeIndex, InputData& input, Single deltaTime)
		                                    endif
                                            
		                                    System.UInt16 childCount4 = item2.ChildCount
		                                    local29 += 1
		                                endif
                                        

		                                if (local7 == 0)
                                            goto INSN_181DCEDDF
                                        endif
		                            endif
                                    

		                            System.Int32 localRepeats = Stunlock.Sequencer.FlowEventBlob.GetLocalRepeats()

		                            if (local29 >= localRepeats)
                                        goto INSN_181DCEDD7
                                    endif
		                            ulong local40 = 0
		                            ulong local41 = 0

		                            ProjectM.Sequencer.UpdateFlowEventsSystem.SetStateRecursive(nodeIndex, input, local40) //(Int32 nodeIndex, InputData& input, EventStateEnum state)

		                            ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult startResult3 = ProjectM.Sequencer.UpdateFlowEventsSystem.StartNodeRecursive()

		                            INSN_181DCEDD7:
		                            . = 2
		                        endif
                                
		                    endif
                            
		                    return local41
		                endif
                        
		                ulong local44 = 0
		                ulong local45 = 0

		                ProjectM.Sequencer.UpdateFlowEventsSystem/StartResult startResult4 = ProjectM.Sequencer.UpdateFlowEventsSystem.StartNodeRecursive(eventState, nodeIndex, input, local45) //(EventStruct& eventState, Int32 nodeIndex, InputData& input, Single startOffset)
		            endif
                    
		            ulong local48 = 0
		            return local48
		        endif
                
		        System.ArgumentOutOfRangeException argumentOutOfRangeException = new System.ArgumentOutOfRangeException()

		        argumentOutOfRangeException..ctor()

		        INSN_181DCEE74:
		        System.ArgumentOutOfRangeException argumentOutOfRangeException2 = new System.ArgumentOutOfRangeException()

		        argumentOutOfRangeException2..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Sequencer.UpdateFlowEventsSystem.<>GetEntityQuery_ForUpdateFlowEvents_From()
		this.<>UpdateFlowEvents_entityQuery = constant10
		this._Query = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Sequencer.UpdateFlowEventsSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateFlowEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("UpdateFlowEvents", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>UpdateFlowEvents_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local14[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalControlled_39 = constant28
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForUpdateFlowEvents_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.SequenceInstance>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.EventStateElement>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Stunlock.Sequencer.BlackboardElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Stunlock.Sequencer.SequenceAsset>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdateFlowEventsSystem
	static System.Void Initialize$<>c__DisplayClass_UpdateFlowEvents_RunWithoutJobSystem_000022B4$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


