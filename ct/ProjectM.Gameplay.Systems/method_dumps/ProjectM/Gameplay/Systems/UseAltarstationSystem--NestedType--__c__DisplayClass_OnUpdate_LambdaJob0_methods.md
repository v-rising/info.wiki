Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Altarstation& altarstation)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 96 = 96

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = ProjectM.InventoryUtilitiesServer.TryGetInventoryBuffer()

		if (boolean != False)

		    T item = .Item
		      = .

		    Unity.Entities.DynamicBuffer`1<T> item2 = .Item

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(entity) //(Entity entity)

		    if (boolean2 != False)
		        ulong local16 = 0

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        ProjectM.CastleBuilding.CastleHeartConnection componentData = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>(local16) //(Entity entity)
		          = componentData.

		        Unity.Entities.EntityManager entityManager4 = .EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		        if (boolean3 != False)

		            System.Boolean isProcessing = entityManager4.IsProcessing
		        endif
                
		        Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> bonusHashLookupMap = this.bonusHashLookupMap

		        System.Single resourceRequirementsMultiplier = .GetResourceRequirementsMultiplier()
		        ulong local27 = 0

		        Unity.Entities.EntityManager entityManager5 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.AltarRequirementBuffer> buffer = .GetBuffer<ProjectM.AltarRequirementBuffer>(local27) //(Entity entity)

		        System.Int32 length = .Length

		        if (length <= 0)
                    goto INSN_181A2093B
                endif

		        ProjectM.AltarRequirementBuffer item3 = .Item

		        ProjectM.AltarRequirementBuffer item4 = .Item

		        T item5 = .Item

		        .set_Item()
		        local4 += 1

		        System.Int32 length2 = .Length
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.UseAltarstationSystem/<>c__DisplayClass6_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleWorkstation> getCastleWorkstation = displayClass.getCastleWorkstation
		Unity.Entities.LookupCache m_Cache = displayClass.getCastleWorkstation.m_Cache
		this.getCastleWorkstation = getCastleWorkstation
		Unity.Entities.BufferFromEntity`1<ProjectM.StationBonusBuffer> getStationBonuses = displayClass.getStationBonuses
		this.getCastleWorkstation.m_Cache = m_Cache
		  = displayClass.
		this.getStationBonuses = getStationBonuses
		this. = m_Cache
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> bonusHashLookupMap = displayClass.bonusHashLookupMap
		this.bonusHashLookupMap = bonusHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.UseAltarstationSystem/<>c__DisplayClass6_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleWorkstation> getCastleWorkstation = this.getCastleWorkstation
		Unity.Entities.LookupCache m_Cache = this.getCastleWorkstation.m_Cache
		displayClass.getCastleWorkstation = getCastleWorkstation
		Unity.Entities.BufferFromEntity`1<ProjectM.StationBonusBuffer> getStationBonuses = this.getStationBonuses
		displayClass.getCastleWorkstation.m_Cache = m_Cache
		  = this.
		displayClass.getStationBonuses = getStationBonuses
		displayClass. = m_Cache
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> bonusHashLookupMap = this.bonusHashLookupMap
		displayClass.bonusHashLookupMap = bonusHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Altarstation altarstation = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.UseAltarstationSystem componentSystem, ProjectM.Gameplay.Systems.UseAltarstationSystem/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UseAltarstationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.UseAltarstationSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


