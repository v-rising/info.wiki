Type: <>c__DisplayClass_RegisterCastleData_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.RegisterPrefabEvent& registerEvent, ProjectM.CastleClaimData& upgradeData)

		this.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass64_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.CastleClaimData> castleClaimHashLookupMap = displayClass.castleClaimHashLookupMap
		this.castleClaimHashLookupMap = castleClaimHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass64_0& displayClass)
		displayClass.castleClaimHashLookupMap = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.RegisterPrefabEvent registerPrefabEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.CastleClaimData castleClaimData = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.GameDataSystem componentSystem, ProjectM.GameDataSystem/<>c__DisplayClass64_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GameDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass64_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1/ProjectM.RunWithoutJobSystem_00000B55$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1 <>c__DisplayClass_RegisterCastleData_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterCastleData_LambdaJob1>()
		return


