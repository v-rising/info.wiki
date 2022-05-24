Type: <>c__DisplayClass_UpdateRefining


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Refinementstation& station, ProjectM.CastleWorkstation& castleWorkstation, ProjectM.EditableTileModel& editableTileModel, Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer>& bonuses, Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer>& recipes)
		System.Int32 96 = 96
		ulong local9 = 0

		if (station.Active != local9)
		    ulong local10 = 0
		    station.Status = local10
		      = station.

		    System.Boolean boolean = ProjectM.InventoryUtilities.TryGetInventoryWithoutCopy()

		    if (boolean != False)
		        Unity.Entities.Entity _Entity = station.OutputInventoryEntity._Entity
		        ProjectM.PrefabGUID currentRecipeGuid = station.CurrentRecipeGuid

		        System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		        if (boolean2 != False)

		            T item = .Item
		              = .

		            System.Boolean boolean3 = .HasComponent()

		            if (boolean3 != False)

		                ProjectM.Pylonstation item2 = .Item
		                  = item2.

		                System.Boolean isProcessing = .IsProcessing
		            endif
                    

		            System.Single resourceRequirementsMultiplier = .GetResourceRequirementsMultiplier()

		            Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		            System.Boolean boolean4 = ProjectM.InventoryUtilities.CanCraftRecipe()

		            if (boolean4 == False)
                        goto INSN_181A24F07
                    endif

		            INSN_181A24F07:

		            Unity.Collections.NativeArray`1<T> nativeArray2 = .AsNativeArray()

		            ProjectM.PrefabGUID matchingRecipe = ProjectM.InventoryUtilities.GetMatchingRecipe()
		            station.CurrentRecipeGuid = matchingRecipe

		            System.Boolean boolean5 = .HasValue()
		            station.IsWorking = boolean5

		            System.Boolean boolean6 = .HasValue()

		            if (boolean6 == False)
                        goto INSN_181A25191
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean6 != False)
                        goto INSN_181A24FCA
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean6 != False)
                        goto INSN_181A24FCA
                    endif

		            INSN_181A24FCA:
		            station.Progress = local10

		            TValue item3 = .Item
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap = this.stationBonusLookupMap

		            System.Single progressSpeedMultiplier = .GetProgressSpeedMultiplier()
		            Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap2 = this.stationBonusLookupMap

		            System.Boolean boolean7 = .HasBloodEssence()

		            if (boolean7 == False)
                        goto INSN_181A2508E
                    endif

		            if ( == local10)
                        goto INSN_181A2507B
                    endif

		            INSN_181A2507B:
		            System.Single local47 = progressSpeedMultiplier * this.deltaTime
		            station.Progress = local47

		            INSN_181A2508E:
		            System.Int64 local48 = 3
		            station.Status = local48

		            Unity.Entities.DynamicBuffer`1<T> item4 = .Item
		              = item4.

		            Unity.Collections.NativeArray`1<T> nativeArray3 = .AsNativeArray()

		            System.Boolean boolean8 = ProjectM.InventoryUtilities.HasFreeStackSpaceForItems()

		            if (boolean8 == False)
                        goto INSN_181A25181
                    endif
		             += 64

		            .Enqueue(_Entity) //(T value)
		            station.Progress = local51
		            station.IsWorking = local10

		            INSN_181A25181:
		            station.Progress = constant40
		            station.Status = 2

		            INSN_181A25191:
		            System.Int64 local53 = 1
		            station.Progress = local10
		            station.Status = local53
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining
	System.Void ReadFromDisplayClass(ProjectM.UpdateRefiningSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap = displayClass.stationBonusLookupMap
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.stationBonusLookupMap = stationBonusLookupMap
		this.entityManager = entityManager
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = displayClass.recipeHashLookupMap
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		this.recipeHashLookupMap = recipeHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = displayClass.itemHashLookupMap
		this.itemHashLookupMap = itemHashLookupMap
		Unity.Collections.NativeQueue`1<ProjectM.UpdateRefiningSystem/ToFinishData> toFinish = displayClass.toFinish
		this.toFinish = toFinish
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining
	System.Void WriteToDisplayClass(ProjectM.UpdateRefiningSystem/<>c__DisplayClass5_0& displayClass)
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> stationBonusLookupMap = this.stationBonusLookupMap
		displayClass.stationBonusLookupMap = stationBonusLookupMap
		displayClass.entityManager = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = this.recipeHashLookupMap
		System.Single deltaTime = this.deltaTime
		displayClass.deltaTime = deltaTime
		displayClass.recipeHashLookupMap = recipeHashLookupMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.ItemData> itemHashLookupMap = this.itemHashLookupMap
		displayClass.itemHashLookupMap = itemHashLookupMap
		Unity.Collections.NativeQueue`1<ProjectM.UpdateRefiningSystem/ToFinishData> toFinish = this.toFinish
		displayClass.toFinish = toFinish
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		System.Int32 80 = 80
		firstEntityIndex = chunkIndex

		ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.CastleWorkstation> runtime_castleWorkstation = runtimes.runtime_castleWorkstation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.StationBonusBuffer> runtime_bonuses = runtimes.runtime_bonuses
		  = runtimes.
		  = runtimes.
		this._runtimes = local8

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Refinementstation refinementstation = .For(local5) //(Int32 i)

		    ProjectM.CastleWorkstation castleWorkstation = .For(local5) //(Int32 i)

		    ProjectM.EditableTileModel editableTileModel = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining
	System.Void ScheduleTimeInitialize(ProjectM.UpdateRefiningSystem componentSystem, ProjectM.UpdateRefiningSystem/<>c__DisplayClass5_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdateRefiningSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass5_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleHeartConnection> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleHeartConnection>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_CastleHeartConnection_0 = constant14
		this._ComponentDataFromEntity_CastleHeartConnection_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Pylonstation> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Pylonstation>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Pylonstation_1 = constant17
		this._ComponentDataFromEntity_Pylonstation_1.m_Cache = m_Cache2

		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.RecipeOutputBuffer>()
		  = bufferFromEntity.
		this._BufferFromEntity_RecipeOutputBuffer_2 = constant19
		this. = m_Cache2
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining/ProjectM.RunWithoutJobSystem_00000CFE$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining <>c__DisplayClass_UpdateRefining = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UpdateRefiningSystem/ProjectM.<>c__DisplayClass_UpdateRefining>()
		return


