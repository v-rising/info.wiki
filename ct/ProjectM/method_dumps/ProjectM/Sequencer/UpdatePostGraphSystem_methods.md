Type: UpdatePostGraphSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local3[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Age>()
		local3[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LifeTime>()
		local3[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ScreenShake>()
		local3[3] = componentType4

		Unity.Entities.Entity entity = .CreateEntity(local3) //(ComponentType[] types)
		this._ScreenShakePrefab = entity
		ulong local10 = 0
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._ScreenShakeOutputs = local10
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem
	System.Void OnUpdate()
		ulong local3 = 0
		ulong local4 = 0
		ulong local7 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.HybridCameraData>()

		if (boolean == False)
		    ulong local10 = 0
		    System.Int32 1 = 1
		    System.Int32 2 = 2

		    ..ctor(local10, 2, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		else

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		    Unity.Entities.DynamicBuffer`1<ProjectM.HybridCameraFrustumPlanes> buffer = .GetBuffer<ProjectM.HybridCameraFrustumPlanes>()

		    Unity.Entities.DynamicBuffer`1<Unity.Mathematics.float4> dynamicBuffer = .Reinterpret<Unity.Mathematics.float4>()

		    Unity.Collections.NativeArray`1<T> nativeArray = .ToNativeArray()
		endif
        

		System.Boolean boolean2 = base.HasSingleton<ProjectM.Network.LocalCharacter>()

		if (boolean2 == False)
            goto INSN_181DD1C29
        endif

		Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()

		INSN_181DD1C29:

		[instruction error - managed method being called is null]

		if (local4 == 0)
            goto INSN_181DD1C82
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		  = componentData.

		INSN_181DD1C82:
		ulong local29 = 0

		System.Boolean boolean3 = base.HasSingleton<ProjectM.HybridCameraData>()

		if (boolean3 == False)
            goto INSN_181DD1D5E
        endif

		ProjectM.HybridCameraData singleton = .GetSingleton<ProjectM.HybridCameraData>()
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.
		  = singleton.

		INSN_181DD1D5E:
		ulong local37 = 0
		ulong local38 = 0

		System.Int32 frameCount = UnityEngine.Time.frameCount

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		Unity.Entities.World world = .World

		Unity.Core.TimeData time = world.Time

		.Clear()

		Unity.Entities.World world2 = base.World

		ProjectM.Sequencer.AnimatorParameterSystem existingSystem = world2.GetExistingSystem<ProjectM.Sequencer.AnimatorParameterSystem>()
		Unity.Collections.NativeList`1<ProjectM.Sequencer.AnimatorParameterSystem/Entry> _Entries = existingSystem._Entries

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local60 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_181DD1EB0
        endif
		 += 8

		INSN_181DD1EB0:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		ulong local65 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant72 != 0)
            goto INSN_181DD2304
        endif

		.WriteToDisplayClass()

		System.Int32 length = local48.Length

		if (length <= 0)
            goto INSN_181DD22CA
        endif
		ulong local73 = 0

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		Unity.Entities.Entity entity = .Instantiate(local73) //(Entity srcEntity)

		if (length != 0)
            goto INSN_181DD20CD
        endif

		UnityEngine.Vector3 onUnitSphere = UnityEngine.Random.onUnitSphere
		System.Single single = onUnitSphere.z

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single2 = eulerAngles.z

		[instruction error - managed method being called is null]
		  = single2.

		INSN_181DD20CD:

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		.SetComponentData<ProjectM.LifeTime>()

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		[instruction error - managed method being called is null]
		  = entityManager7.
		System.Int32 2 = 2
		ulong local105 = 0

		[instruction error - managed method being called is null]
		local65 += 1

		System.Int32 length2 = local48.Length

		INSN_181DD22CA:
		throw new System.MissingMethodException()
		return
		throw new System.NullReferenceException()

		INSN_181DD2304:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem
	static System.Void UpdateScreenShakeEvent(ProjectM.Sequencer.ScreenShakeEvent& screenShakeEvent, Stunlock.Sequencer.InputData& input, Stunlock.Sequencer.UpdateData& updateData, Unity.Collections.NativeList`1<ProjectM.Sequencer.ScreenShakeOutput> screenShakeOutputs)
		System.Int32 currentFrame = input.CurrentFrame

		System.Boolean boolean = .RanLastFrame(currentFrame) //(Int32 currentFrame)

		if (boolean == False)
		    Stunlock.Sequencer.Blackboard blackboard = input.Blackboard

		    Unity.Entities.Entity entity = .Read<Unity.Entities.Entity>(blackboard) //(Blackboard blackboard)

		    if (screenShakeEvent.ScreenShakeSpace <= 1)
		        ulong local11 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (entity != 0)
                    goto INSN_181DD2DB1
                endif

		        [instruction error - managed method being called is null]

		        if (entity != 0)
                    goto INSN_181DD2DB1
                endif
		    endif
            

		    if (screenShakeEvent.ScreenShakeSpace != -3)
                goto INSN_181DD2CE9
            endif
		    ulong local15 = 0

		    [instruction error - managed method being called is null]

		    if (entity == 0)
                goto INSN_181DD2CE9
            endif

		    System.Single single = .Read<System.Single>(local15) //(Blackboard blackboard)

		    System.Single single2 = .Read<System.Single>(local15) //(Blackboard blackboard)

		    if (entity != 0)
                goto INSN_181DD2C55
            endif

		    INSN_181DD2C55:

		    System.Single single3 = .Read<System.Single>()
		      = entity.
		    System.Single single4 = updateData.LocalControlledPosition.z

		    if (single >= )
                goto INSN_181DD2CE9
            endif

		    INSN_181DD2CE9:

		    System.Single scaledDuration = .GetScaledDuration()

		    Unity.Mathematics.float3 float3 = .Read<Unity.Mathematics.float3>()
		    System.Single single5 = float3.z

		    System.Single single6 = .Read<System.Single>()

		    System.Single single7 = .Read<System.Single>()
		    ProjectM.ScreenShakeSpaceEnum screenShakeSpace = screenShakeEvent.ScreenShakeSpace

		    screenShakeOutputs.Add()

		    INSN_181DD2DB1:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem
	static System.Void UpdateAnimationParameterNode(ProjectM.Sequencer.AnimatorParameterEvent& animationParameterEvent, Stunlock.Sequencer.InputData& input, Unity.Collections.NativeList`1<ProjectM.Sequencer.AnimatorParameterSystem/Entry> animatorParameterEntries)
		System.Int32 92 = 92
		ulong local4 = 0

		if (input.Hidden == local4)

		    [instruction error - managed method being called is null]

		    if (constant10 == 0)
		        Stunlock.Sequencer.Blackboard blackboard = input.Blackboard
		        ulong local7 = 0

		        Unity.Entities.Entity entity = .Read<Unity.Entities.Entity>(blackboard) //(Blackboard blackboard)
		        Stunlock.Sequencer.Blackboard blackboard2 = input.Blackboard

		        System.Int32 int32 = .Read<System.Int32>(blackboard2) //(Blackboard blackboard)
		        Unity.Collections.FixedString64 parameterName = animationParameterEvent.ParameterName
		          = animationParameterEvent.
		        ProjectM.Sequencer.AnimatorParameterTypeEnum parameterType = animationParameterEvent.ParameterType
		        System.Byte byte0014 = animationParameterEvent.ParameterName.bytes.offset0016.byte0014
		        System.Byte byte00142 = animationParameterEvent.ParameterName.bytes.offset0032.byte0014

		        if (parameterType == 0)
		            Stunlock.Sequencer.Blackboard blackboard3 = input.Blackboard

		            System.Single single = .Read<System.Single>(blackboard3) //(Blackboard blackboard)
		        endif
                

		        if (parameterType != 1)
                    goto INSN_181DD2A5F
                endif
		        Stunlock.Sequencer.Blackboard blackboard4 = input.Blackboard

		        System.Int32 int322 = .Read<System.Int32>(blackboard4) //(Blackboard blackboard)
		        ProjectM.Sequencer.AnimatorParameterTypeEnum parameterType2 = animationParameterEvent.ParameterType

		        INSN_181DD2A5F:

		        if (parameterType2 != 2)
                    goto INSN_181DD2A7F
                endif
		        Stunlock.Sequencer.Blackboard blackboard5 = input.Blackboard

		        System.Boolean boolean = .Read<System.Boolean>(blackboard5) //(Blackboard blackboard)

		        INSN_181DD2A7F:

		        animatorParameterEntries.Add()
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem
	static System.Void UpdateAnimationNode(Unity.Entities.EntityManager entityManager, ProjectM.Sequencer.AnimationEvent& animationEvent, Stunlock.Sequencer.InputData& input)
		ulong local3 = 0

		if (input.Hidden == local3)

		    Stunlock.Sequencer.EventStruct eventStruct = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<Stunlock.Sequencer.EventStruct>()

		    if (eventStruct.State == 1)
		        Stunlock.Sequencer.Blackboard blackboard = input.Blackboard

		        Unity.Entities.Entity entity = .Read<Unity.Entities.Entity>(blackboard) //(Blackboard blackboard)

		        System.Boolean boolean = .HasComponent<ProjectM.Hybrid.UseHybridModel>(entity) //(Entity entity)

		        if (boolean != False)

		            System.Boolean boolean2 = .HasComponent<ProjectM.AnimationStateBuffer>(entity) //(Entity entity)

		            if (boolean2 != False)

		                System.Single scaledDuration = eventStruct.GetScaledDuration()

		                if (eventStruct.IsInfiniteDuration != False)
		                else
		                    ulong local11 = 0

		                    if (local11 >= scaledDuration)
                                goto INSN_181DD28B2
                            endif
		                endif
                        

		                Unity.Collections.FixedString128 fixedString128 = Unity.Collections.FixedString64.op_Implicit()
		                  = fixedString128.
		                System.Byte byte0014 = fixedString128.bytes.offset0016.byte0014
		                System.Byte byte00142 = fixedString128.bytes.offset0032.byte0014
		                System.Byte byte00143 = fixedString128.bytes.offset0048.byte0014
		                System.Byte byte00144 = fixedString128.bytes.offset0096.byte0014

		                System.Single single = .Read<System.Single>()

		                System.Single single2 = .Read<System.Single>()

		                System.Single single3 = .Read<System.Single>()

		                System.Boolean boolean3 = .Read<System.Boolean>()

		                System.Int32 int32 = .Read<System.Int32>()

		                Unity.Entities.DynamicBuffer`1<ProjectM.AnimationStateBuffer> buffer = .GetBuffer<ProjectM.AnimationStateBuffer>()
		                animationEvent.ImportanceParameter = constant41
		                animationEvent.ImportanceParameter = byte00144
		                animationEvent.ImportanceParameter = constant41
		                animationEvent.ImportanceParameter = byte00144
		                animationEvent.ImportanceParameter = constant41
		                animationEvent.ImportanceParameter = byte00144
		                animationEvent.ImportanceParameter = constant41
		                animationEvent.ImportanceParameter = constant41
		                animationEvent.ImportanceParameter = byte00144
		                animationEvent.ImportanceParameter = constant41
		                animationEvent.ImportanceParameter = local14

		                [instruction error - managed method being called is null]

		                System.Int32 int322 = .Add()
		            endif
                    
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Sequencer.UpdatePostGraphSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant21 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant21' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local13 = 1
		Unity.Entities.ComponentType[] local14 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local14[0] = componentType

		[instruction error - managed method being called is null]
		System.Int64 local17 = 1
		this._SingletonEntityQuery_HybridCameraData_42 = constant27
		Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalCharacter>()
		local18[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalCharacter_43 = constant34
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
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

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000022D8$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


