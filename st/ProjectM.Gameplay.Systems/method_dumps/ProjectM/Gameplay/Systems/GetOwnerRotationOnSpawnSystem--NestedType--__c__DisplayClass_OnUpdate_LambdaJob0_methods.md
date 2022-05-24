Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GetOwnerRotation& getOwnerRotationOnSpawn)
		ProjectM.GetOwnerRotationComponent/GetRotationSource rotationSource = getOwnerRotationOnSpawn.RotationSource

		if (rotationSource != 3)
		    ulong local5 = 0

		    if (rotationSource == 1)

		        System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		        if (boolean != False)

		            T item = .Item
		              = .
		        endif
                

		        if (getOwnerRotationOnSpawn.RotationSource != local5)
                    goto INSN_180525618
                endif

		        System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		        if (boolean2 == False)
                    goto INSN_180525618
                endif

		        ProjectM.EntityOwner item2 = .Item

		        INSN_180525618:

		        if (getOwnerRotationOnSpawn.RotationSource != 2)
                    goto INSN_180525665
                endif

		        System.Boolean boolean3 = .HasComponent(entity) //(Entity entity)

		        if (boolean3 == False)
                    goto INSN_180525665
                endif

		        T item3 = .Item

		        INSN_180525665:

		        System.Boolean boolean4 = .HasComponent()

		        if (boolean4 == False)
                    goto INSN_180526000
                endif
		        Unity.Mathematics.quaternion identity = Unity.Mathematics.quaternion.identity

		        if (constant51 == 0)
                    goto INSN_180525E42
                endif

		        if (constant50 <= 1)
                    goto INSN_180525CB6
                endif

		        if (constant51 == 3)
                    goto INSN_180525AFF
                endif

		        if (constant51 == 4)
                    goto INSN_18052591C
                endif

		        if (constant51 != 5)
                    goto INSN_180525FDF
                endif

		        System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		        if (boolean5 == False)
                    goto INSN_180525F0C
                endif

		        System.Boolean boolean6 = .HasComponent()

		        if (boolean6 == False)
                    goto INSN_180525F0C
                endif

		        T item4 = .Item
		          = .

		        T item5 = .Item
		          = .

		        System.Boolean boolean7 = .HasComponent()

		        if (boolean7 == False)
                    goto INSN_180525FDF
                endif

		        T item6 = .Item
		          = .

		        Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalizesafe()
		        System.Single single = float3.z

		        [instruction error - managed method being called is null]
		          = single.

		        [instruction error - managed method being called is null]
		          = local5.

		        UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.LookRotation()

		        [instruction error - managed method being called is null]

		        INSN_18052591C:

		        System.Boolean boolean8 = .HasComponent()

		        if (boolean8 == False)
                    goto INSN_180525F0C
                endif

		        System.Boolean boolean9 = .HasComponent()

		        if (boolean9 == False)
                    goto INSN_180525F0C
                endif

		        T item7 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        System.Boolean boolean10 = .HasComponent()

		        if (boolean10 == False)
                    goto INSN_180525FDF
                endif

		        T item8 = .Item
		          = .

		        Unity.Mathematics.float3 float32 = Unity.Mathematics.math.normalizesafe()
		        System.Single single2 = float32.z

		        [instruction error - managed method being called is null]
		          = single2.

		        INSN_180525AFF:

		        System.Boolean boolean11 = .HasComponent()

		        if (boolean11 == False)
                    goto INSN_180525F0C
                endif

		        System.Boolean boolean12 = .HasComponent(entity) //(Entity entity)

		        if (boolean12 == False)
                    goto INSN_180525F0C
                endif

		        T item9 = .Item
		          = .

		        T item10 = .Item
		          = .

		        Unity.Mathematics.float3 float33 = Unity.Mathematics.math.normalizesafe()
		        System.Single single3 = float33.z

		        [instruction error - managed method being called is null]
		          = single3.

		        [instruction error - managed method being called is null]
		          = local5.

		        UnityEngine.Quaternion quaternion2 = UnityEngine.Quaternion.LookRotation()

		        INSN_180525CB6:

		        System.Boolean boolean13 = .HasComponent()

		        if (boolean13 == False)
                    goto INSN_180525F0C
                endif

		        System.Boolean boolean14 = .HasComponent()

		        if (boolean14 == False)
                    goto INSN_180525F0C
                endif

		        T item11 = .Item
		          = .
		          = .

		        T item12 = .Item
		          = .

		        if (constant158 == 2)
                    goto INSN_180525D81
                endif

		        System.Boolean boolean15 = .TryGetAimDirectionPlane()

		        if (boolean15 != False)
                    goto INSN_180525E0A
                endif

		        INSN_180525D81:

		        Unity.Mathematics.float3 float34 = Unity.Mathematics.math.normalizesafe()
		        System.Single single4 = float34.z

		        INSN_180525E0A:

		        [instruction error - managed method being called is null]
		          = single4.

		        INSN_180525E42:

		        System.Boolean boolean16 = .HasComponent()

		        if (boolean16 == False)
                    goto INSN_180525E7A
                endif

		        T item13 = .Item

		        INSN_180525E7A:

		        [instruction error - managed method being called is null]
		        System.Single offsetDegreesClockwise = getOwnerRotationOnSpawn.OffsetDegreesClockwise
		        ulong local79 = 0

		        Unity.Transforms.Rotation item14 = .get_Item(single4, local79, offsetDegreesClockwise) //(Entity )

		        UnityEngine.Quaternion quaternion3 = UnityEngine.Quaternion.op_Multiply()

		        [instruction error - managed method being called is null]

		        INSN_180525F0C:

		        if (getOwnerRotationOnSpawn.InverseRotation == local5)
                    goto INSN_180525FBE
                endif

		        [instruction error - managed method being called is null]
		          = .

		        Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.quaternion.LookRotation()

		        INSN_180525FBE:

		        .set_Item()

		        INSN_180525FDF:

		        INSN_180526000:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.GetOwnerRotation getOwnerRotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(GetOwnerRotationOnSpawnSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityCreator> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.EntityCreator>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_EntityCreator_0 = constant20
		this. = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_EntityOwner_1 = constant24
		this._ComponentDataFromEntity_EntityOwner_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Buff_2 = constant28
		this._ComponentDataFromEntity_Buff_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PrefabGUID>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_PrefabGUID_3 = constant31
		this._ComponentDataFromEntity_PrefabGUID_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Rotation_4 = constant35
		this._ComponentDataFromEntity_Rotation_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityAimData> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.EntityAimData>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_EntityAimData_5 = constant39
		this._ComponentDataFromEntity_EntityAimData_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity7 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_Translation_6 = constant43
		this._ComponentDataFromEntity_Translation_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityInput> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.EntityInput>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_EntityInput_7 = constant47
		this._ComponentDataFromEntity_EntityInput_7.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellTarget> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.SpellTarget>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_SpellTarget_8 = constant48
		this._ComponentDataFromEntity_SpellTarget_8.m_Cache = m_Cache9
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000013FF$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.GetOwnerRotationOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


