Type: <>c__DisplayClass_OnUpdate_LambdaJob3


	Generated Pseudocode:

	Declaring Type: TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.LocalToWorld& localToWorld, ProjectM.TutorialPointPosition& tutorialPointPosition)

		if (constant1 == 16)
		      = localToWorld.
		      = localToWorld.
		      = localToWorld.

		    Unity.Mathematics.float3 position = this.Position
		      = this.
		    System.Single triggerRange = tutorialPointPosition.TriggerRange
		    System.Single single = position.z
		    this.addQuest = True
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ReadFromDisplayClass(TutorialSystem/<>c__DisplayClass13_1& displayClass)
		  = displayClass.
		this. = 
		System.Boolean addQuest = displayClass.addQuest
		this.addQuest = addQuest
		return



	Generated Pseudocode:

	Declaring Type: TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void WriteToDisplayClass(TutorialSystem/<>c__DisplayClass13_1& displayClass)
		  = this.
		displayClass. = 
		System.Boolean addQuest = this.addQuest
		displayClass.addQuest = addQuest
		return



	Generated Pseudocode:

	Declaring Type: TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.LocalToWorld localToWorld = .For(local5) //(Int32 i)

		    ProjectM.TutorialPointPosition tutorialPointPosition = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3
	System.Void ScheduleTimeInitialize(TutorialSystem componentSystem, TutorialSystem/<>c__DisplayClass13_1& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(TutorialSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass13_1& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3 <>c__DisplayClass_OnUpdate_LambdaJob3 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<TutorialSystem/<>c__DisplayClass_OnUpdate_LambdaJob3>()
		return


