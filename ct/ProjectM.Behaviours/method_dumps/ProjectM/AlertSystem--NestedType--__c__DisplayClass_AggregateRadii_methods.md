Type: <>c__DisplayClass_AggregateRadii


	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AggregateRadii
	System.Void OriginalLambdaBody(ProjectM.GainAlertByVicinity& gainAlertByVicinity, ProjectM.AlertModifiers& alertModifiers, Unity.Entities.DynamicBuffer`1<ProjectM.AggroCandidateBufferElement>& aggroCandidateBuffer)

		System.Int32 length = .Length

		if (length != 0)

		    if (constant9 == 2)
		          = gainAlertByVicinity.
		    else
		    endif
            
		    System.UInt16 _Identifier = alertModifiers.CircleRadiusFactor._Identifier
		      = gainAlertByVicinity.

		    [instruction error - managed method being called is null]
		    gainAlertByVicinity.AggregatedCircleRadius = constant4
		      = alertModifiers.

		    [instruction error - managed method being called is null]
		    gainAlertByVicinity.AggregatedConeRadius = constant4
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AggregateRadii
	System.Void ReadFromDisplayClass(ProjectM.AlertSystem/<>c__DisplayClass0_0& displayClass)
		ProjectM.TimeOfDay timeOfDay = displayClass.timeOfDay
		this.timeOfDay = timeOfDay
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AggregateRadii
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AggregateRadii/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.AggroCandidateBufferElement> runtime_aggroCandidateBuffer = runtimes.runtime_aggroCandidateBuffer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AggregateRadii
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AggregateRadii/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.GainAlertByVicinity gainAlertByVicinity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AlertModifiers alertModifiers = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AlertSystem/ProjectM.<>c__DisplayClass_AggregateRadii
	System.Void ScheduleTimeInitialize(ProjectM.AlertSystem componentSystem, ProjectM.AlertSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AlertSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return


