Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.HideWeapon& hideWeapon)
		ulong local5 = 0
		  = hideWeapon.

		[instruction error - managed method being called is null]

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_1821C7494
            endif

		    ProjectM.EntityOwner item = .Item
		else

		    T item2 = .Item
		endif
        

		System.Boolean boolean3 = .HasComponent()

		if (boolean3 == False)
            goto INSN_1821C78E2
        endif

		System.Boolean boolean4 = .HasComponent(entity) //(Entity entity)

		if (boolean4 == False)
            goto INSN_1821C77C2
        endif

		System.Boolean boolean5 = .HasComponent(entity) //(Entity entity)

		if (boolean5 == False)
            goto INSN_1821C77C2
        endif

		System.Boolean boolean6 = .HasComponent(entity) //(Entity entity)

		if (boolean6 == False)
            goto INSN_1821C77C2
        endif

		T item3 = .Item

		ProjectM.EntityOwner item4 = .Item

		System.Boolean boolean7 = .HasComponent()

		if (boolean7 == False)
            goto INSN_1821C77BE
        endif
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = constant54
		  = boolean7.
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = 
		  = boolean7.
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = constant54
		  = boolean7.
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = 
		  = boolean7.
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = constant54
		  = boolean7.
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = 
		  = boolean7.
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = constant54
		  = boolean7.
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = constant54
		  = boolean7.
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = 
		  = boolean7.
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = constant54
		  = boolean7.
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = boolean7

		Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		if (constant32 == 3)
            goto INSN_1821C76CF
        endif

		[instruction error - managed method being called is null]

		if (constant32 != 1)
            goto INSN_1821C7667
        endif

		System.Boolean isPreCasting = .IsPreCasting()

		if (isPreCasting != False)
            goto INSN_1821C774B
        endif

		INSN_1821C7667:

		if (constant32 != 2)
            goto INSN_1821C768E
        endif

		System.Boolean isPostCasting = .IsPostCasting()

		if (isPostCasting != False)
            goto INSN_1821C774B
        endif

		INSN_1821C768E:

		if (constant32 != 0)
            goto INSN_1821C774B
        endif

		System.Boolean isPostCasting2 = .IsPostCasting()

		if (isPostCasting2 != False)
            goto INSN_1821C774B
        endif

		System.Boolean isPreCasting2 = .IsPreCasting()

		if (isPreCasting2 != False)
            goto INSN_1821C774B
        endif

		INSN_1821C76CF:

		[instruction error - managed method being called is null]

		if (isPreCasting2 == False)
            goto INSN_1821C7700
        endif

		if ( == isPreCasting2)
            goto INSN_1821C771C
        endif

		INSN_1821C7700:

		if ( == isPreCasting2)
            goto INSN_1821C771C
        endif

		INSN_1821C771C:

		INSN_1821C774B:

		.set_Item()

		if (0 != 0)
            goto INSN_1821C77BE
        endif

		System.Boolean boolean8 = .HasComponent()

		if (boolean8 == False)
            goto INSN_1821C77AE
        endif
		EntityCommandBufferSafe commandBuffer = this.commandBuffer

		ProjectM.Shared.DestroyUtility.Destroy()

		INSN_1821C77AE:
		ulong local42 = 0

		INSN_1821C77BE:

		INSN_1821C77C2:

		System.Boolean boolean9 = .HasComponent()

		if (boolean9 != False)
            goto INSN_1821C789C
        endif

		[instruction error - managed method being called is null]

		System.Boolean boolean10 = .TryGetValue()

		if (boolean10 == False)
            goto INSN_1821C789C
        endif
		EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		T item5 = .Item
		  = .

		T item6 = .Item
		ulong local50 = 0

		ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()

		INSN_1821C789C:

		.SetComponent<ProjectM.HideWeapon>()

		INSN_1821C78E2:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HideWeaponSystem/<>c__DisplayClass2_0& displayClass)
		System.Double serverTime = displayClass.serverTime
		  = displayClass.
		this.serverTime = serverTime
		this.getBuff = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = displayClass.getEntityOwner
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.getEntityOwner.m_Cache
		this.getEntityOwner = getEntityOwner
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = displayClass.prefabMap
		this.getEntityOwner.m_Cache = m_Cache
		this.prefabMap = prefabMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HideWeaponSystem/<>c__DisplayClass2_0& displayClass)
		System.Double serverTime = this.serverTime
		  = this.
		displayClass.serverTime = serverTime
		displayClass.getBuff = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> getEntityOwner = this.getEntityOwner
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.getEntityOwner.m_Cache
		displayClass.getEntityOwner = getEntityOwner
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabMap = this.prefabMap
		displayClass.getEntityOwner.m_Cache = m_Cache
		displayClass.prefabMap = prefabMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.HideWeapon hideWeapon = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HideWeaponSystem componentSystem, ProjectM.Gameplay.Systems.HideWeaponSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HideWeaponSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Translation_0 = constant16
		this._ComponentDataFromEntity_Translation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.HideWeaponDuringCast> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.HideWeaponDuringCast>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_HideWeaponDuringCast_1 = constant20
		this._ComponentDataFromEntity_HideWeaponDuringCast_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityState> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.AbilityState>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_AbilityState_2 = constant24
		this._ComponentDataFromEntity_AbilityState_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Shared_3 = constant28
		this._ComponentDataFromEntity_AbilityBar_Shared_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInstance> componentDataFromEntity5 = .GetComponentDataFromEntity<Stunlock.Sequencer.SequenceInstance>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_SequenceInstance_4 = constant32
		this._ComponentDataFromEntity_SequenceInstance_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity6 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Rotation_5 = constant34
		this._ComponentDataFromEntity_Rotation_5.m_Cache = m_Cache6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000145C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HideWeaponSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


