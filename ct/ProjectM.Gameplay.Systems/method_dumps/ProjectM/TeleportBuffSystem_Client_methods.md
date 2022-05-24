Type: TeleportBuffSystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Client
	System.Void OnUpdate()
		System.Int32 88 = 88
		ulong local3 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 80 = 80

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant9 == 0)

		    if (local14 != 0)
		        System.UInt32 local16 = local14 - 1
		    endif
            

		    [instruction error - managed method being called is null]

		    .CompleteDependency()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    .Execute()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant17 != 0)
                goto INSN_18229ADF4
            endif
		    return
		endif
        

		INSN_18229ADF4:



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Client
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Client
	System.Void <OnUpdate>b__0_0(Unity.Entities.Entity entity, ProjectM.TeleportBuff& teleportBuff, ProjectM.FadeToBlack_Manual& fadeToBlack, ProjectM.Buff& buff, ProjectM.Age& age)

		System.Boolean boolean = base.HasComponent<ProjectM.PrefabGUID>(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.PrefabGUID component = base.GetComponent<ProjectM.PrefabGUID>(entity) //(Entity entity)
		    System.Int32 local10 = component.GuidHash
		endif
        
		  = teleportBuff.

		ProjectM.DebugHelper.LogIfNaN()
		ulong local14 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean2 = .HasComponent<Unity.Transforms.Translation>(local14) //(Entity entity)

		if (boolean2 == False)
            goto INSN_18229AF5F
        endif

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		  = teleportBuff.

		.SetComponentData<Unity.Transforms.Translation>()

		INSN_18229AF5F:
		ulong local19 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean3 = .HasComponent<ProjectM.LastTranslation>(local19) //(Entity entity)

		if (boolean3 == False)
            goto INSN_18229AFC0
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		  = teleportBuff.

		.SetComponentData<ProjectM.LastTranslation>()

		INSN_18229AFC0:
		ulong local24 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Boolean boolean4 = .HasComponent<ProjectM.Network.LocalCharacter>(local24) //(Entity entity)

		if (boolean4 == False)
            goto INSN_18229B007
        endif

		if (teleportBuff.SetCameraRotationOnTeleport == False)
            goto INSN_18229B007
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager
		System.Single endCameraRotation = teleportBuff.EndCameraRotation

		ProjectM.Scripting.Game/Camera.RotateCameraToWorldSpaceYaw(entityManager6, endCameraRotation) //(EntityManager entityManager, Single yaw)

		INSN_18229B007:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Client
	System.Void <OnUpdate>b__0_1(ProjectM.TeleportBuff& teleportBuff, ProjectM.Buff& buff)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<Unity.Transforms.Translation>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		      = teleportBuff.

		    .SetComponentData<Unity.Transforms.Translation>()
		endif
        

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.LastTranslation>()

		if (boolean2 == False)
            goto INSN_18229B141
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		  = teleportBuff.

		.SetComponentData<ProjectM.LastTranslation>()

		INSN_18229B141:

		if (teleportBuff.SetCameraRotationOnTeleport == False)
            goto INSN_18229B161
        endif

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		System.Single endCameraRotation = teleportBuff.EndCameraRotation

		ProjectM.Scripting.Game/Camera.RotateCameraToWorldSpaceYaw(entityManager5, endCameraRotation) //(EntityManager entityManager, Single yaw)

		INSN_18229B161:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.TeleportBuffSystem_Client.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		ulong local4 = 0
		ulong local5 = 0
		System.Int32 constant7 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant6

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant7' (constant value of type System.UInt16)}, local4, local5) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.TeleportBuffSystem_Client.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant11 = 1
		this.<>OnUpdate_LambdaJob1_entityQuery = constant10

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant11' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.TeleportBuff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FadeToBlack_Manual>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Age>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TeleportBuffSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportBuff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FadeToBlack_Manual>()
		local7[0] = componentType3
		entityQueryDesc.None = local7

		[instruction error - managed method being called is null]
		componentSystem. = constant35
		return componentSystem
		throw new System.NullReferenceException()


