Type: <>c__DisplayClass_DebugGameplayEvents


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.GameplayEvent& gameplayEvent, ProjectM.EntityOwner& entityOwner)

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.GameplayEvent_Debug item = .Item
		endif
        
		System.Object[] local6 = new System.Object[12]

		Unity.Entities.World world = .World
		System.String Name = world.<Name>k__BackingField

		if (Name == 0)
            goto INSN_1821C2615
        endif

		if (world == 0)
            goto INSN_1821C2A46
        endif

		INSN_1821C2615:
		local6[0] = Name
		System.Int32 currentFrame = this.currentFrame

		if (currentFrame == 0)
            goto INSN_1821C266C
        endif

		if (currentFrame == 0)
            goto INSN_1821C2A66
        endif

		INSN_1821C266C:
		local6[1] = currentFrame

		if (currentFrame == 0)
            goto INSN_1821C26C1
        endif

		if (currentFrame == 0)
            goto INSN_1821C2A86
        endif

		INSN_1821C26C1:
		local6[2] = currentFrame
		  = gameplayEvent.

		if (currentFrame == 0)
            goto INSN_1821C2718
        endif

		if (currentFrame == 0)
            goto INSN_1821C2AA6
        endif

		INSN_1821C2718:
		local6[3] = currentFrame

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, spellSource) //(EntityManager entityManager, Entity entity)

		if (debugName == 0)
            goto INSN_1821C2773
        endif

		if (debugName == 0)
            goto INSN_1821C2AC6
        endif

		INSN_1821C2773:
		local6[4] = debugName
		Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		if (spellSource2 == 0)
            goto INSN_1821C27C6
        endif

		if (spellSource2 == 0)
            goto INSN_1821C2AE6
        endif

		INSN_1821C27C6:
		local6[5] = spellSource2

		Unity.Entities.EntityManager entityManager2 = .EntityManager
		Unity.Entities.Entity target = gameplayEvent.Target

		System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName(entityManager2, target) //(EntityManager entityManager, Entity entity)

		if (debugName2 == 0)
            goto INSN_1821C2821
        endif

		if (debugName2 == 0)
            goto INSN_1821C2B06
        endif

		INSN_1821C2821:
		local6[6] = debugName2
		Unity.Entities.Entity target2 = gameplayEvent.Target

		if (target2 == 0)
            goto INSN_1821C2874
        endif

		if (target2 == 0)
            goto INSN_1821C2B26
        endif

		INSN_1821C2874:
		local6[7] = target2

		Unity.Entities.EntityManager entityManager3 = .EntityManager
		Unity.Entities.Entity spellTarget = gameplayEvent.SpellTarget

		System.String debugName3 = UnsafeEntityManagerUtility.GetDebugName(entityManager3, spellTarget) //(EntityManager entityManager, Entity entity)

		if (debugName3 == 0)
            goto INSN_1821C28CF
        endif

		if (debugName3 == 0)
            goto INSN_1821C2B46
        endif

		INSN_1821C28CF:
		local6[8] = debugName3
		Unity.Entities.Entity spellTarget2 = gameplayEvent.SpellTarget

		if (spellTarget2 == 0)
            goto INSN_1821C2922
        endif

		if (spellTarget2 == 0)
            goto INSN_1821C2B66
        endif

		INSN_1821C2922:
		local6[9] = spellTarget2
		System.Single single = gameplayEvent.Position.z

		if (single == 0)
            goto INSN_1821C297E
        endif

		if (single == 0)
            goto INSN_1821C2B86
        endif

		INSN_1821C297E:
		local6[10] = single
		System.Single single2 = gameplayEvent.OriginPosition.z
		single = single2

		if (single2 == 0)
            goto INSN_1821C29DA
        endif

		if (single2 == 0)
            goto INSN_1821C2BA6
        endif

		INSN_1821C29DA:
		local6[11] = single

		System.String string = System.String.Format("{0} GAMEPLAY_EVENT (f: {1}, t: {2}): Id: {3} SpellSource: {4} ({5}) Target: {6} ({7}) SpellTarget: {8} ({9}) Position: {10}) OriginPosition: {11}) ", local6) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_1821C2A46:

		INSN_1821C2A66:

		INSN_1821C2A86:

		INSN_1821C2AA6:

		INSN_1821C2AC6:

		INSN_1821C2AE6:

		INSN_1821C2B06:

		INSN_1821C2B26:

		INSN_1821C2B46:

		INSN_1821C2B66:

		INSN_1821C2B86:

		INSN_1821C2BA6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_1& displayClass)
		this.<>4__this = 0
		this.currentFrame = constant4
		System.Double currentTime = displayClass.currentTime
		this.currentTime = currentTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_1& displayClass)
		displayClass.CS$<>8__locals1 = constant2
		System.Int32 currentFrame = this.currentFrame
		displayClass.currentFrame = currentFrame
		System.Double currentTime = this.currentTime
		displayClass.currentTime = currentTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.GameplayEvent gameplayEvent = .For(local5) //(Int32 i)

		    ProjectM.EntityOwner entityOwner = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.HandleGameplayEventsSystem componentSystem, ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/<>c__DisplayClass21_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(HandleGameplayEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass21_1& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.GameplayEvent_Debug> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.GameplayEvent_Debug>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_GameplayEvent_Debug_0 = constant10
		this._ComponentDataFromEntity_GameplayEvent_Debug_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents <>c__DisplayClass_DebugGameplayEvents = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.HandleGameplayEventsSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_DebugGameplayEvents>()
		return


