Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.WeaponLevel& weaponLevel, ProjectM.Buff& buff)

		System.Boolean boolean = this.HasComponent()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)
		            ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		            Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.
		              = boolean2.

		            [instruction error - managed method being called is null]

		            Unity.Entities.DynamicBuffer`1<T> item = .Item
		            ulong local14 = 0
		            System.Int32 3 = 3

		            ProjectM.ModificationId modificationId = .ApplyModification()
		            weaponLevel.ModificationId = modificationId

		            System.Boolean boolean3 = .HasComponent()

		            if (boolean3 != False)

		                ProjectM.ControlledBy item2 = .Item
		                EntityCommandBufferSafe commandBuffer = this.commandBuffer

		                ProjectM.Gameplay.Systems.ArmorLevelSystem_Spawn.CreateEquipmentLevelChangedEvent()
		            endif
                    
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getEquipmentLevel = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getWeaponLevelModifications = displayClass.getWeaponLevelModifications
		this. = 
		  = displayClass.
		this.getWeaponLevelModifications = getWeaponLevelModifications
		this. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = displayClass.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = displayClass.modificationStruct
		this.modificationStruct = modificationStruct
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> getControlledBy = displayClass.getControlledBy
		this.modificationStruct.ModificationReferences = modificationReferences
		Unity.Entities.LookupCache m_Cache = displayClass.getControlledBy.m_Cache
		this.getControlledBy = getControlledBy
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.getControlledBy.m_Cache = m_Cache
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getEquipmentLevel = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> getWeaponLevelModifications = this.getWeaponLevelModifications
		displayClass. = 
		  = this.
		displayClass.getWeaponLevelModifications = getWeaponLevelModifications
		displayClass. = 
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = this.modificationStruct.ModificationReferences
		ProjectM.ModificationStructure modificationStruct = this.modificationStruct
		displayClass.modificationStruct = modificationStruct
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.ControlledBy> getControlledBy = this.getControlledBy
		displayClass.modificationStruct.ModificationReferences = modificationReferences
		Unity.Entities.LookupCache m_Cache = this.getControlledBy.m_Cache
		displayClass.getControlledBy = getControlledBy
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.getControlledBy.m_Cache = m_Cache
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.WeaponLevel weaponLevel = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn componentSystem, ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(WeaponLevelSystem_Spawn componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_000016F2$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.WeaponLevelSystem_Spawn/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


