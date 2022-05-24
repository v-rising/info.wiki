Type: <>c__DisplayClass_UpdateLineRendererPositionElement


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement
	System.Void OriginalLambdaBody(HybridLineRenderers hybridLineRenderers, Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.LineRendererPositionElement>& parameters)
		ulong local3 = 0

		System.Int32 length = parameters.Length

		if (length > 0)

		    T item = .Item
		    HybridLineRendererComponent[] lineRenderers = hybridLineRenderers.LineRenderers
		    HybridLineRendererComponent hybridLineRendererComponent = lineRenderers[local7]
		      = .

		    hybridLineRendererComponent.SetPosition()
		    local3 += 1

		    System.Int32 length2 = parameters.Length
		endif
        
		HybridLineRendererComponent[] lineRenderers2 = hybridLineRenderers.LineRenderers
		System.Int32 length3 = lineRenderers2.Length

		if (local3 >= length3)
            goto INSN_1820392BA
        endif
		HybridLineRendererComponent hybridLineRendererComponent2 = lineRenderers2[local3]

		hybridLineRendererComponent2.Refresh()
		local3 += 1

		INSN_1820392BA:
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Sequencer.LineRendererPositionElement> runtime_parameters = runtimes.runtime_parameters
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    HybridLineRenderers hybridLineRenderers = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    this.OriginalLambdaBody()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.ParticleLifetimeSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(ParticleLifetimeSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement <>c__DisplayClass_UpdateLineRendererPositionElement = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateLineRendererPositionElement>()
		return


