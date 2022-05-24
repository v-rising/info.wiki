Type: <>c__DisplayClass_DrawDebug_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.UI.AnalyzeBloodFountainPlacement& operation, Unity.Entities.DynamicBuffer`1<ProjectM.UI.AnalyzeBloodFountainPlacement_BlockBuffer>& blockBuffer, ProjectM.PreviewPlacementBuff& previewBuff)
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item

		    Unity.Mathematics.float2 float2 = ProjectM.Tiles.SpaceConversion.TileToWorld()

		    T item2 = .Item
		      = .

		    if (constant21 != 0)

		        if (constant21 != 0)

		            if (constant21 != 0)

		                if (constant21 == 1)

		                    UnityEngine.Color red = UnityEngine.Color.red
		                else

		                    UnityEngine.Color green = UnityEngine.Color.green
		                else

		                    UnityEngine.Color yellow = UnityEngine.Color.yellow
		                else

		                    UnityEngine.Color black = UnityEngine.Color.black
		                endif
                        
		                local4 += 1

		                System.Int32 length2 = .Length
		            endif
                    
		            System.Int32 successfulPlacements = operation.SuccessfulPlacements

		            if (operation.DoneAnalyzing != False)
                        goto INSN_181A555E1
                    endif

		            INSN_181A555E1:

		            System.String string = System.String.Format("{0} Successful Castle Territory Places", successfulPlacements) //(String format, Object arg0)

		            UnityEngine.Debug.Log(string) //(Object message)
		            return
		        endif
                
		        System.NotImplementedException notImplementedException = new System.NotImplementedException()

		        notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.UI.AnalyzeBloodFountainPlacement analyzeBloodFountainPlacement = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.PreviewPlacementBuff previewPlacementBuff = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.AnalyzeBloodFountainPlacementSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(AnalyzeBloodFountainPlacementSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0/ProjectM.UI.RunWithoutJobSystem_00000315$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0 <>c__DisplayClass_DrawDebug_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.AnalyzeBloodFountainPlacementSystem/ProjectM.UI.<>c__DisplayClass_DrawDebug_LambdaJob0>()
		return


