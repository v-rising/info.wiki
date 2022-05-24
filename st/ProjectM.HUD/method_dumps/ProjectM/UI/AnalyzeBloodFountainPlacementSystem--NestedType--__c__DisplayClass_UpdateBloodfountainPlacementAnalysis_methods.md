Type: <>c__DisplayClass_UpdateBloodfountainPlacementAnalysis


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_UpdateBloodfountainPlacementAnalysis
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.AnalyzeBloodFountainPlacement& operation, Unity.Entities.DynamicBuffer`1<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>& blockBuffer, ProjectM.PreviewPlacementBuff& previewBuff)
		ulong local5 = 0

		[instruction error - managed method being called is null]

		if (local5 == 0)

		    ProjectM.UI.AnalyzeBloodFountainPlacementSystem.UpdateOperation()

		    if (operation.DoneAnalyzing == False)
		        ulong local10 = 0
		        ulong local11 = 0

		        System.Boolean boolean = ProjectM.UI.AnalyzeBloodFountainPlacementSystem.TryFindNextToCheck()

		        if (boolean == False)
                    goto INSN_1805D5998
                endif

		        if (local11 != -1)

		            T item = .Item

		            Unity.Mathematics.int2 int2 = ProjectM.UI.AnalyzeBloodFountainPlacementSystem.BufferIndexToBlock()

		            Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		            Unity.Mathematics.float3 float3 = Float2Extensions.Float3FromXz()

		            UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		            [instruction error - managed method being called is null]
		            ulong local26 = 0
		            local10 += 1

		            System.Int64 workingSet = System.Environment.WorkingSet
		            ulong local31 = 0

		            ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation operation = ProjectM.CastleBuilding.Placement.GetPlacementResult/Operation.Create()

		            ProjectM.CastleBuilding.Placement.PlacementResult result = ProjectM.CastleBuilding.Placement.GetPlacementResult.GetResult(local26, local31) //(Operation& operation, JobData& jobData)
		            local26.m_value = constant29
		            System.Boolean has_value = result.UserTeam.has_value
		            local26. = has_value
		              = result.
		            local26. = constant29
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.CreateTileModelData> tileModelsToCreate = result.TileModelsToCreate
		            local26. = tileModelsToCreate
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.MoveTileModelData> tileModelsToMove = result.TileModelsToMove
		            local26. = tileModelsToMove
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.BlockedTileModelData> tileModelsToBlock = result.TileModelsToBlock
		            local26. = tileModelsToBlock
		            Unity.Collections.NativeMultiHashMap`2<System.Int32,ProjectM.CastleBuilding.Placement.TileModelBlockReasonData> blockReasonsPerBlockedTileModel = result.BlockReasonsPerBlockedTileModel
		            local26. = blockReasonsPerBlockedTileModel
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DestroyTileModelData> tileModelsToDestroy = result.TileModelsToDestroy
		            local26. = tileModelsToDestroy
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.AttachTileModelData> tileModelsToAttach = result.TileModelsToAttach
		            local26. = tileModelsToAttach
		            Unity.Collections.NativeList`1<ProjectM.CastleBuilding.Placement.DetachTileModelData> tileModelsToDetach = result.TileModelsToDetach
		            local26. = tileModelsToDetach

		            System.Int32 length = local26.Length

		            if (length != 0)

		                blockBuffer.set_Item()
		            else

		                blockBuffer.set_Item()
		                length += int2

		                ProjectM.UI.AnalyzeBloodFountainPlacementSystem.TryQueueBlockForAnalyze()
		                length += int2

		                ProjectM.UI.AnalyzeBloodFountainPlacementSystem.TryQueueBlockForAnalyze()
		                length += int2

		                ProjectM.UI.AnalyzeBloodFountainPlacementSystem.TryQueueBlockForAnalyze()
		                length += int2

		                ProjectM.UI.AnalyzeBloodFountainPlacementSystem.TryQueueBlockForAnalyze()
		            endif
                    

		            blockBuffer.Dispose()
		        endif
                
		    endif
            
		    return

		    INSN_1805D5998:
		    operation.DoneAnalyzing = True
		endif
        

		.RemoveComponent<ProjectM.UI.AnalyzeBloodFountainPlacement>(entity) //(Entity e)

		.RemoveComponent<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>(entity) //(Entity e)



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_UpdateBloodfountainPlacementAnalysis
	System.Void ReadFromDisplayClass(ProjectM.UI.AnalyzeBloodFountainPlacementSystem/<>c__DisplayClass9_0& displayClass)
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.bloodFountainBlueprint = constant1
		Unity.Entities.Entity localCharacter = displayClass.localCharacter
		this.localCharacter = localCharacter
		Unity.Entities.Entity territoryTesterPrefab = displayClass.territoryTesterPrefab
		this.territoryTesterPrefab = territoryTesterPrefab
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_UpdateBloodfountainPlacementAnalysis
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_UpdateBloodfountainPlacementAnalysis/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer> runtime_blockBuffer = runtimes.runtime_blockBuffer
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_UpdateBloodfountainPlacementAnalysis
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_UpdateBloodfountainPlacementAnalysis/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    ProjectM.UI.AnalyzeBloodFountainPlacement analyzeBloodFountainPlacement = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.PreviewPlacementBuff previewPlacementBuff = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_UpdateBloodfountainPlacementAnalysis
	System.Void ScheduleTimeInitialize(ProjectM.UI.AnalyzeBloodFountainPlacementSystem componentSystem, ProjectM.UI.AnalyzeBloodFountainPlacementSystem/<>c__DisplayClass9_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AnalyzeBloodFountainPlacementSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass9_0& displayClass)
		return


