Type: <>c__DisplayClass_HandleHailMessage_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.HailMessage& hailMessage, Unity.Entities.DynamicBuffer`1<ProjectM.Network.HailMessageBuffer>& hailMessageBuffer)
		ulong local3 = 0

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		System.Boolean isCreated = .IsCreated

		if (isCreated != False)
		    throw new System.MissingMethodException()
		endif
        
		this. = constant22
		System.Int32 lengthBits = hailMessage.LengthBits
		this. = lengthBits

		System.Int32 length = .Length
		ulong local13 = 0
		System.Int32 1 = 1
		System.Int32 4 = 4

		..ctor(length, 4, 1) //(Int32 length, Allocator allocator, NativeArrayOptions options)
		this. = local13

		.CopyFrom()
		ProjectM.Replays.ClientReplayRecorderSystem <>4__this = this.<>4__this
		  = this.

		<>4__this.RewriteReplayHeader()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Replays.ClientReplayRecorderSystem/<>c__DisplayClass26_0& displayClass)
		ProjectM.Replays.ReplayHeaders/V1 replayHeader = displayClass.replayHeader
		Unity.Collections.NativeArray`1<System.Byte> hailMessage = displayClass.replayHeader.HailMessage
		this.replayHeader = replayHeader
		this. = hailMessage
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Replays.ClientReplayRecorderSystem/<>c__DisplayClass26_0& displayClass)
		  = this.
		displayClass.replayHeader = constant1
		displayClass.replayHeader.HailMessage = 
		ProjectM.Replays.ClientReplayRecorderSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.HailMessage hailMessage = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Replays.ClientReplayRecorderSystem componentSystem, ProjectM.Replays.ClientReplayRecorderSystem/<>c__DisplayClass26_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientReplayRecorderSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass26_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0 <>c__DisplayClass_HandleHailMessage_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Replays.ClientReplayRecorderSystem/ProjectM.Replays.<>c__DisplayClass_HandleHailMessage_LambdaJob0>()
		return


