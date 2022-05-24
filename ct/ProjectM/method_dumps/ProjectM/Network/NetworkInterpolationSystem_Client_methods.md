Type: NetworkInterpolationSystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client
	System.Void OnUpdate()

		Unity.Core.TimeData time = base.Time

		Unity.Core.TimeData time2 = base.Time
		System.Single deltaTime = time2.DeltaTime

		System.Boolean boolean = base.HasSingleton<ProjectM.Network.DisableNetworkInterpolation>()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local19 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant19 != 0)
            goto INSN_183762FFF
        endif

		.WriteToDisplayClass()
		return

		INSN_183762FFF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client
	static System.Void DoInterpolation(System.Double currentTime, System.Single deltaTime, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.Velocity& velocity, ProjectM.MoveVelocity& moveVelocity, ProjectM.Network.NetworkInterpolated_Client& client)

		System.Boolean isNaN = System.Double.IsNaN(currentTime) //(Double d)

		if (isNaN == False)

		    System.Boolean isNaN2 = System.Double.IsNaN(currentTime) //(Double d)

		    if (isNaN2 == False)

		        if (isNaN2 <= False)
		        endif
                

		        if (isNaN2 <= False)
                    goto INSN_183762AAC
                endif

		        INSN_183762AAC:

		        if (isNaN2 <= False)
                    goto INSN_183762AEF
                endif
		        ulong local14 = 0

		        [instruction error - managed method being called is null]

		        if (isNaN != False)
                    goto INSN_183762AD6
                endif

		        INSN_183762AD6:

		        [instruction error - managed method being called is null]
		        ulong local16 = 0

		        if (isNaN != False)
                    goto INSN_183762AEC
                endif

		        if (local16 <= local14)
                    goto INSN_183762AEF
                endif

		        INSN_183762AEC:

		        INSN_183762AEF:
		          = translation.

		        Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()
		        System.Single single = float3.z
		        translation. = single
		        rotation.Value = constant29

		        Unity.Mathematics.float3 float32 = Float2Extensions.Float3FromXz(local16, deltaTime) //(float2 value, Single y)
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client
	static System.Void GotNewRemoteClientCommand(System.Double currentTime, System.Double remoteCommandDelta, Unity.Transforms.Translation& translation, ProjectM.LastTranslation& lastTranslation, Unity.Transforms.Rotation& rotation, ProjectM.Velocity& velocity, ProjectM.MoveVelocity& moveVelocity, ProjectM.Network.NetworkInterpolated_Client& client, ProjectM.Network.NetworkInterpolated_Shared& shared)
		  = translation.
		System.Int32 1 = 1
		remoteCommandDelta = currentTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Network.NetworkInterpolationSystem_Client.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[7]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.LastTranslation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Velocity>()
		local4[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityInput>()
		local4[4] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.NetworkInterpolated_Client>()
		local4[5] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkInterpolated_Shared>()
		local4[6] = componentType7
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.DestroyTag>()
		local12[0] = componentType8
		entityQueryDesc.None = local12
		entityQueryDesc.Options = 8

		[instruction error - managed method being called is null]
		componentSystem. = constant50
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002A34$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


