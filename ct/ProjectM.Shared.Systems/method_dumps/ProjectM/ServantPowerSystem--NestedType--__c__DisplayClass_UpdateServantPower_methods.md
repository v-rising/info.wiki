Type: <>c__DisplayClass_UpdateServantPower


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ServantPower& servantPower, ProjectM.UnitLevel& unitLevel, ProjectM.ServantEquipment& equipment)
		ulong local5 = 0

		System.Single itemLevel = ProjectM.ServantPowerSystem.GetItemLevel()
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		System.Single itemLevel2 = ProjectM.ServantPowerSystem.GetItemLevel()
		System.Int32 1 = 1

		[instruction error - managed method being called is null]

		System.Single itemLevel3 = ProjectM.ServantPowerSystem.GetItemLevel()
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		itemLevel = itemLevel3

		System.Single itemLevel4 = ProjectM.ServantPowerSystem.GetItemLevel()
		System.Int32 1 = 1

		[instruction error - managed method being called is null]
		itemLevel2 = itemLevel4

		System.Single itemLevel5 = ProjectM.ServantPowerSystem.GetItemLevel()
		System.Int32 2 = 2

		[instruction error - managed method being called is null]
		itemLevel = itemLevel5

		System.Single itemLevel6 = ProjectM.ServantPowerSystem.GetItemLevel()

		[instruction error - managed method being called is null]
		servantPower.GearLevel = itemLevel6

		System.Int32 int32 = UnityEngine.Mathf.RoundToInt(itemLevel6) //(Single f)
		unitLevel.Level = int32
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower
	System.Void ReadFromDisplayClass(ProjectM.ServantPowerSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.weaponLevels = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ArmorLevelSource> armorLevels = displayClass.armorLevels
		this. = 
		Unity.Entities.LookupCache m_Cache = displayClass.armorLevels.m_Cache
		this.armorLevels = armorLevels
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellLevelSource> spellLevels = displayClass.spellLevels
		this.armorLevels.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = displayClass.spellLevels.m_Cache
		this.spellLevels = spellLevels
		this.spellLevels.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower
	System.Void WriteToDisplayClass(ProjectM.ServantPowerSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.weaponLevels = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ArmorLevelSource> armorLevels = this.armorLevels
		displayClass. = 
		Unity.Entities.LookupCache m_Cache = this.armorLevels.m_Cache
		displayClass.armorLevels = armorLevels
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.SpellLevelSource> spellLevels = this.spellLevels
		displayClass.armorLevels.m_Cache = m_Cache
		Unity.Entities.LookupCache m_Cache2 = this.spellLevels.m_Cache
		displayClass.spellLevels = spellLevels
		displayClass.spellLevels.m_Cache = m_Cache2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.UnitLevel> runtime_unitLevel = runtimes.runtime_unitLevel
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ServantPower servantPower = .For(local5) //(Int32 i)

		    ProjectM.UnitLevel unitLevel = .For(local5) //(Int32 i)

		    ProjectM.ServantEquipment servantEquipment = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower
	System.Void ScheduleTimeInitialize(ProjectM.ServantPowerSystem componentSystem, ProjectM.ServantPowerSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantPowerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower/ProjectM.RunWithoutJobSystem_0000002E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower <>c__DisplayClass_UpdateServantPower = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ServantPowerSystem/ProjectM.<>c__DisplayClass_UpdateServantPower>()
		return


