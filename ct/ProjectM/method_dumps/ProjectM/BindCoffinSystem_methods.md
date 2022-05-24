Type: BindCoffinSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.BindCoffinSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local2 = 0

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.BindCoffinSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BindCoffinSystem
	System.Void <OnUpdate>b__0_0(ProjectM.SpellTarget& interactTarget, ProjectM.EntityOwner& entityOwner)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.RespawnPoint>()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.ControlledBy>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager

		        ProjectM.ControlledBy componentData = .GetComponentData<ProjectM.ControlledBy>()

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        System.Boolean boolean3 = .HasComponent<ProjectM.RespawnPointOwnerBuffer>()

		        if (boolean3 != False)

		            Unity.Entities.EntityManager entityManager5 = base.EntityManager

		            ProjectM.RespawnPoint componentData2 = .GetComponentData<ProjectM.RespawnPoint>()

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		            Unity.Entities.DynamicBuffer`1<ProjectM.RespawnPointOwnerBuffer> buffer = this.GetBuffer<ProjectM.RespawnPointOwnerBuffer>()

		            [instruction error - managed method being called is null]

		            System.Int32 length = .Length

		            T item = .Item
		              = .

		            Unity.Entities.EntityManager entityManager7 = base.EntityManager

		            System.Boolean boolean4 = .HasComponent<ProjectM.RespawnPoint>()

		            if (boolean4 != False)

		                Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                ProjectM.RespawnPoint componentData3 = this.GetComponentData<ProjectM.RespawnPoint>()

		                if (constant50 == 1)
		                    ProjectM.PrefabGUID spawnSleepingBuff = componentData3.SpawnSleepingBuff

		                    if (spawnSleepingBuff == constant50)
                                goto INSN_181DDD217
                            endif
		                endif
                        

		                if (constant50 != 2)
                            goto INSN_181DDD22B
                        endif
		                ProjectM.PrefabGUID spawnSleepingBuff2 = componentData3.SpawnSleepingBuff

		                if (spawnSleepingBuff2 != constant50)
                            goto INSN_181DDD22B
                        endif

		                INSN_181DDD217:

		                .RemoveAtSwapBack(length) //(Int32 index)
		            endif
                    

		            Unity.Entities.EntityManager entityManager9 = base.EntityManager

		            System.Boolean boolean5 = .HasComponent<ProjectM.Network.NetworkId>()

		            if (boolean5 == False)
                        goto INSN_181DDD28E
                    endif

		            Unity.Entities.EntityManager entityManager10 = base.EntityManager

		            ProjectM.Network.NetworkId componentData4 = .GetComponentData<ProjectM.Network.NetworkId>()

		            INSN_181DDD28E:

		            [instruction error - managed method being called is null]
		              = componentData4.

		            System.Int32 int32 = .Add()

		            if ( != 1)
                        goto INSN_181DDD3A8
                    endif

		            Unity.Entities.EntityManager entityManager11 = base.EntityManager

		            Unity.Entities.Entity entity = .CreateEntity()

		            Unity.Entities.EntityManager entityManager12 = base.EntityManager

		            ProjectM.PrefabGUID componentData5 = .GetComponentData<ProjectM.PrefabGUID>()

		            Unity.Entities.EntityManager entityManager13 = base.EntityManager

		            System.Boolean boolean6 = .AddComponentData<ProjectM.ProgressAchievementEventV2>()

		            INSN_181DDD3A8:

		            Unity.Entities.EntityManager entityManager14 = base.EntityManager

		            .SetComponentData<ProjectM.RespawnPoint>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.BindCoffinSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.BindCoffin>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellTarget>()
		local5[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local5[2] = componentType3
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant32 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant32' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BindCoffinSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.BindCoffin>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SpellTarget>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()


