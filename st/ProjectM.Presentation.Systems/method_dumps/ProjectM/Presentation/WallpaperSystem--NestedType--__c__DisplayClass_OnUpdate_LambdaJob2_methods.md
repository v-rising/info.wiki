Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.WallpaperForceDamaged& forceDamaged, ProjectM.ChangeModelWhenDecaying& changeModelWhenDecaying, ProjectM.CastleBuilding.CastleHeartConnection& castleHeartConnection, ProjectM.Health& health)
		System.Int32 96 = 96

		System.Boolean boolean = .TryGetSyncedEntity()

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        System.Boolean boolean3 = .TryGetSyncedEntity()

		        if (boolean3 != False)

		            System.Boolean boolean4 = .HasComponent()

		            if (boolean4 != False)

		                T item = .Item

		                if (boolean4 > False)
                            goto INSN_180A881F9
                        endif
		            endif
                    

		            T item2 = .Item
		              = .
		              = .
		              = .
		              = .
		              = .

		            System.Boolean isProcessing = .IsProcessing

		            if (isProcessing != False)
                        goto INSN_180A881F4
                    endif

		            [instruction error - managed method being called is null]
		            System.Int64 local24 = 0x38000000
		            local24 += constant32
		            forceDamaged.Value = constant32

		            INSN_180A881F4:
		        else
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.Presentation.WallpaperSystem/<>c__DisplayClass5_0& displayClass)
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.Presentation.WallpaperSystem/<>c__DisplayClass5_0& displayClass)
		displayClass.serverTime = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.ChangeModelWhenDecaying> runtime_changeModelWhenDecaying = runtimes.runtime_changeModelWhenDecaying
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.WallpaperForceDamaged wallpaperForceDamaged = .For(local5) //(Int32 i)

		    ProjectM.ChangeModelWhenDecaying changeModelWhenDecaying = .For(local5) //(Int32 i)

		    ProjectM.CastleBuilding.CastleHeartConnection castleHeartConnection = .For(local5) //(Int32 i)

		    ProjectM.Health health = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.Presentation.WallpaperSystem componentSystem, ProjectM.Presentation.WallpaperSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(WallpaperSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Pylonstation>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Pylonstation_0 = constant13
		this._ComponentDataFromEntity_Pylonstation_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeart> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeart>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_CastleHeart_1 = constant15
		this._ComponentDataFromEntity_CastleHeart_1.m_Cache = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2/ProjectM.Presentation.RunWithoutJobSystem_00000294$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Presentation.WallpaperSystem/ProjectM.Presentation.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


