Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Audio.StudioEventInstance& eventInstance, Unity.Transforms.LocalToWorld& localToWorld)

		FMOD.RESULT description = eventInstance.getDescription()

		FMOD.RESULT soundSize = eventInstance.getSoundSize()

		FMOD.RESULT minimumDistance = eventInstance.getMinimumDistance()

		FMOD.RESULT maximumDistance = eventInstance.getMaximumDistance()

		FMOD.RESULT path = eventInstance.getPath()
		  = localToWorld.
		  = localToWorld.
		  = localToWorld.

		Unity.Mathematics.float3 position = eventInstance.Position
		System.Single single = position.z

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Color white = UnityEngine.Color.white
		ulong local20 = 0

		ProjectM.StunDebug.StunDebug.DrawString()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Audio.StudioEventInstance studioEventInstance = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody(studioEventInstance, localToWorld) //(StudioEventInstance& eventInstance, LocalToWorld& localToWorld)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Audio.DebugSoundEventSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(DebugSoundEventSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.DebugSoundEventSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


