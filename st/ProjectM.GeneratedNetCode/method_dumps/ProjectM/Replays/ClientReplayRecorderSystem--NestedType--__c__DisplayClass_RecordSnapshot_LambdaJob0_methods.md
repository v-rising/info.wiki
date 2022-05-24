Type: <>c__DisplayClass_RecordSnapshot_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Replays.ReplayStoreSnapshotEventBuffer>& replaySnapshotEventBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Replays.ReplayScreenshotBuffer>& replayScreenshotBuffer, ProjectM.Replays.ReplayStoreSnapshotEvent& replaySnapshotEvent)

		.<RecordSnapshot>b__27_0(replaySnapshotEventBuffer, replayScreenshotBuffer, replaySnapshotEvent) //(DynamicBuffer`1& replaySnapshotEventBuffer, DynamicBuffer`1& replayScreenshotBuffer, ReplayStoreSnapshotEvent& replaySnapshotEvent)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    ProjectM.Replays.ReplayStoreSnapshotEvent replayStoreSnapshotEvent = .For(local6) //(Int32 i)

		    this.OriginalLambdaBody()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Replays.ClientReplayRecorderSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(ClientReplayRecorderSystem componentSystem)
		this.hostInstance = componentSystem



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0 <>c__DisplayClass_RecordSnapshot_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_RecordSnapshot_LambdaJob0>()
		return


