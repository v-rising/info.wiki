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
            goto INSN_180A955C5
        endif

		if (world == 0)
            goto INSN_180A959F6
        endif

		INSN_180A955C5:
		local6[0] = Name
		System.Int32 currentFrame = this.currentFrame

		if (currentFrame == 0)
            goto INSN_180A9561C
        endif

		if (currentFrame == 0)
            goto INSN_180A95A16
        endif

		INSN_180A9561C:
		local6[1] = currentFrame

		if (currentFrame == 0)
            goto INSN_180A95671
        endif

		if (currentFrame == 0)
            goto INSN_180A95A36
        endif

		INSN_180A95671:
		local6[2] = currentFrame
		  = gameplayEvent.

		if (currentFrame == 0)
            goto INSN_180A956C8
        endif

		if (currentFrame == 0)
            goto INSN_180A95A56
        endif

		INSN_180A956C8:
		local6[3] = currentFrame

		Unity.Entities.EntityManager entityManager = .EntityManager
		Unity.Entities.Entity spellSource = gameplayEvent.SpellSource

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, spellSource) //(EntityManager entityManager, Entity entity)

		if (debugName == 0)
            goto INSN_180A95723
        endif

		if (debugName == 0)
            goto INSN_180A95A76
        endif

		INSN_180A95723:
		local6[4] = debugName
		Unity.Entities.Entity spellSource2 = gameplayEvent.SpellSource

		if (spellSource2 == 0)
            goto INSN_180A95776
        endif

		if (spellSource2 == 0)
            goto INSN_180A95A96
        endif

		INSN_180A95776:
		local6[5] = spellSource2

		Unity.Entities.EntityManager entityManager2 = .EntityManager
		Unity.Entities.Entity target = gameplayEvent.Target

		System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName(entityManager2, target) //(EntityManager entityManager, Entity entity)

		if (debugName2 == 0)
            goto INSN_180A957D1
        endif

		if (debugName2 == 0)
            goto INSN_180A95AB6
        endif

		INSN_180A957D1:
		local6[6] = debugName2
		Unity.Entities.Entity target2 = gameplayEvent.Target

		if (target2 == 0)
            goto INSN_180A95824
        endif

		if (target2 == 0)
            goto INSN_180A95AD6
        endif

		INSN_180A95824:
		local6[7] = target2

		Unity.Entities.EntityManager entityManager3 = .EntityManager
		Unity.Entities.Entity spellTarget = gameplayEvent.SpellTarget

		System.String debugName3 = UnsafeEntityManagerUtility.GetDebugName(entityManager3, spellTarget) //(EntityManager entityManager, Entity entity)

		if (debugName3 == 0)
            goto INSN_180A9587F
        endif

		if (debugName3 == 0)
            goto INSN_180A95AF6
        endif

		INSN_180A9587F:
		local6[8] = debugName3
		Unity.Entities.Entity spellTarget2 = gameplayEvent.SpellTarget

		if (spellTarget2 == 0)
            goto INSN_180A958D2
        endif

		if (spellTarget2 == 0)
            goto INSN_180A95B16
        endif

		INSN_180A958D2:
		local6[9] = spellTarget2
		System.Single single = gameplayEvent.Position.z

		if (single == 0)
            goto INSN_180A9592E
        endif

		if (single == 0)
            goto INSN_180A95B36
        endif

		INSN_180A9592E:
		local6[10] = single
		System.Single single2 = gameplayEvent.OriginPosition.z
		single = single2

		if (single2 == 0)
            goto INSN_180A9598A
        endif

		if (single2 == 0)
            goto INSN_180A95B56
        endif

		INSN_180A9598A:
		local6[11] = single

		System.String string = System.String.Format("{0} GAMEPLAY_EVENT (f: {1}, t: {2}): Id: {3} SpellSource: {4} ({5}) Target: {6} ({7}) SpellTarget: {8} ({9}) Position: {10}) OriginPosition: {11}) ", local6) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)
		return
		throw new System.NullReferenceException()

		INSN_180A959F6:

		INSN_180A95A16:

		INSN_180A95A36:

		INSN_180A95A56:

		INSN_180A95A76:

		INSN_180A95A96:

		INSN_180A95AB6:

		INSN_180A95AD6:

		INSN_180A95AF6:

		INSN_180A95B16:

		INSN_180A95B36:

		INSN_180A95B56:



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


