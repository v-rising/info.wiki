Type: <>c__DisplayClass_UpdateVisualEffectParameterElement


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement
	System.Void OriginalLambdaBody(HybridVisualEffects hybridVisualEffects, Unity.Entities.DynamicBuffer`1<ProjectM.Sequencer.VisualEffectParameterElement>& parameters)
		System.Int32 88 = 88
		ulong local4 = 0
		ulong local5 = 0
		UnityEngine.VFX.VisualEffect[] visualEffects = hybridVisualEffects.VisualEffects
		System.Int32 length = visualEffects.Length

		if (local4 < length)
		    ulong local8 = 0
		    UnityEngine.VFX.VisualEffect visualEffect = visualEffects[local5]

		    System.Int32 length2 = parameters.Length

		    if (length2 > 0)

		        T item = parameters.Item
		          = .
		          = .
		          = .
		          = .
		        ulong local14 = 0

		        System.String string = .ToString()

		        if (constant17 <= 10)
		            local14 += constant9

		            System.Boolean boolean = visualEffect.HasFloat(string) //(String name)

		            if (boolean != False)

		                [instruction error - managed method being called is null]

		                visualEffect.SetFloat()

		                System.Boolean boolean2 = visualEffect.HasVector2(string) //(String name)

		                if (boolean2 != False)

		                    [instruction error - managed method being called is null]

		                    [instruction error - managed method being called is null]

		                    visualEffect.SetVector2()

		                    System.Boolean boolean3 = visualEffect.HasVector3(string) //(String name)

		                    if (boolean3 != False)

		                        [instruction error - managed method being called is null]
		                          = boolean3.

		                        [instruction error - managed method being called is null]
		                          = boolean3.

		                        visualEffect.SetVector3()

		                        System.Boolean boolean4 = visualEffect.HasVector4(string) //(String name)

		                        if (boolean4 != False)

		                            [instruction error - managed method being called is null]

		                            [instruction error - managed method being called is null]

		                            visualEffect.SetVector4()

		                            System.Boolean boolean5 = visualEffect.HasInt(string) //(String name)

		                            if (boolean5 != False)

		                                [instruction error - managed method being called is null]

		                                visualEffect.SetInt(string, boolean5) //(String name, Int32 i)

		                                System.Boolean boolean6 = visualEffect.HasBool(string) //(String name)

		                                if (boolean6 != False)

		                                    [instruction error - managed method being called is null]

		                                    visualEffect.SetBool(string, boolean6) //(String name, Boolean b)
		                                endif
                                        
		                                local8 += 1

		                                System.Int32 length3 = parameters.Length
		                            endif
                                    
		                            local5 += 1
		                        endif
                                
		                        return
		                        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Sequencer.VisualEffectParameterElement> runtime_parameters = runtimes.runtime_parameters
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    HybridVisualEffects hybridVisualEffects = runtimes.For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    this.OriginalLambdaBody()
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.ParticleLifetimeSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(ParticleLifetimeSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement <>c__DisplayClass_UpdateVisualEffectParameterElement = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.ParticleLifetimeSystem/ProjectM.Sequencer.<>c__DisplayClass_UpdateVisualEffectParameterElement>()
		return


