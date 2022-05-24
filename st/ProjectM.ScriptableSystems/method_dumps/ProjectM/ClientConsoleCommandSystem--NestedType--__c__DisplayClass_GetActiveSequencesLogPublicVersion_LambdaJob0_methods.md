Type: <>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.EventStateElement>& eventStateBuffer, Stunlock.Sequencer.SequenceAsset& sequenceAsset, Stunlock.Sequencer.SequenceInstance& sequenceInstance)
		System.Int32 count = this.count

		System.String string = System.String.Format("({0}) ", count) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder = .Append(string) //(String value)
		ProjectM.ClientConsoleCommandSystem <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.String printableSequenceState = ProjectM.Sequencer.Debugging.SequenceDebugUtility.GetPrintableSequenceState(entityManager, entity) //(EntityManager entityManager, Entity entity)

		System.Text.StringBuilder stringBuilder2 = .Append(printableSequenceState) //(String value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass20_0& displayClass)
		this.sb = constant1
		ProjectM.ClientConsoleCommandSystem <>4__this = displayClass.<>4__this
		System.Int32 count = displayClass.count
		this.<>4__this = <>4__this
		this.count = count



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass20_0& displayClass)
		displayClass.sb = constant1
		ProjectM.ClientConsoleCommandSystem <>4__this = this.<>4__this
		System.Int32 count = this.count
		displayClass.<>4__this = <>4__this
		displayClass.count = count



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Stunlock.Sequencer.SequenceAsset> runtime_sequenceAsset = runtimes.runtime_sequenceAsset
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Stunlock.Sequencer.SequenceAsset sequenceAsset = .For(local5) //(Int32 i)

		    Stunlock.Sequencer.SequenceInstance sequenceInstance = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ClientConsoleCommandSystem componentSystem, ProjectM.ClientConsoleCommandSystem/<>c__DisplayClass20_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ClientConsoleCommandSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass20_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0 <>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ClientConsoleCommandSystem/ProjectM.<>c__DisplayClass_GetActiveSequencesLogPublicVersion_LambdaJob0>()
		return


