Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Audio.UISoundEvent& soundEvent)
		Unity.Entities.EntityArchetype archetype = this.archetype
		ulong local3 = 0

		Unity.Entities.Entity entity = this.CreateEntity(archetype) //(EntityArchetype archetype)

		this.SetComponent<ProjectM.Audio.StudioEvent>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Audio.UIAudioSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Entities.EntityArchetype archetype = displayClass.archetype
		this.archetype = archetype
		this.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Audio.UIAudioSystem/<>c__DisplayClass4_0& displayClass)
		Unity.Entities.EntityArchetype archetype = this.archetype
		displayClass.archetype = archetype
		displayClass.commandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Audio.UISoundEvent uISoundEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(uISoundEvent) //(UISoundEvent& soundEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Audio.UIAudioSystem componentSystem, ProjectM.Audio.UIAudioSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UIAudioSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Audio.UIAudioSystem/ProjectM.Audio.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


