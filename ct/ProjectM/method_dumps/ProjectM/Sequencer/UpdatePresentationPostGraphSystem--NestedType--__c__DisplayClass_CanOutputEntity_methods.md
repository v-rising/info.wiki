Type: <>c__DisplayClass_CanOutputEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Stunlock.Sequencer.SequenceInstance& sequenceInstance, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.EventStateElement>& eventStates, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>& blackBoardBuffer, Stunlock.Sequencer.SequenceAsset& sequenceAsset)
		ulong local6 = 0

		..ctor()

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		Stunlock.Sequencer.SequenceBlob value = .Value

		if (this.particlesEnabled != local6)

		    if ( > local6)

		        ProjectM.Sequencer.ParticleEvent item = .Item

		        ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateParticleEvent()
		        local6 += 1
		    endif
            

		    if ( <= local6)
                goto INSN_1818786A4
            endif
		    Unity.Entities.EntityManager entityManager = this.entityManager

		    ProjectM.Sequencer.AdditionalMaterialEvent item2 = .Item

		    ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateAdditionalMaterial()
		    local6 += 1

		    INSN_1818786A4:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.UpdatePresentationPostGraphSystem/<>c__DisplayClass15_0& displayClass)
		Stunlock.Sequencer.UpdateData updateData = displayClass.updateData
		this.currentTime = constant1
		System.Int32 currentFrame = displayClass.currentFrame
		System.Single single = displayClass.updateData.LocalControlledPosition.z
		this.currentFrame = currentFrame
		System.Boolean particlesEnabled = displayClass.particlesEnabled
		this.updateData = updateData
		this.particlesEnabled = particlesEnabled
		Unity.Collections.NativeArray`1<Unity.Mathematics.float4> frustumPlanes = displayClass.updateData.FrustumPlanes
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.updateData.LocalControlledPosition.z = single
		this.entityManager = entityManager
		this.updateData.FrustumPlanes = frustumPlanes
		Unity.Collections.NativeList`1<ProjectM.Sequencer.VisualEffectOutput> visualEffects = displayClass.visualEffects
		this.visualEffects = visualEffects
		Unity.Collections.NativeList`1<ProjectM.Sequencer.LineRendererOutput> lineRenderers = displayClass.lineRenderers
		this.lineRenderers = lineRenderers
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ParticleOutput> particles = displayClass.particles
		this.particles = particles
		Unity.Collections.NativeList`1<Stunlock.Sequencer.SequenceAssetReference> particlePrefabsToWarmup = displayClass.particlePrefabsToWarmup
		this.particlePrefabsToWarmup = particlePrefabsToWarmup
		Unity.Collections.NativeList`1<ProjectM.Sequencer.AdditionalMaterialOutput> additionalMaterials = displayClass.additionalMaterials
		this.additionalMaterials = additionalMaterials
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity
	System.Void WriteToDisplayClass(ProjectM.Sequencer.UpdatePresentationPostGraphSystem/<>c__DisplayClass15_0& displayClass)
		Stunlock.Sequencer.UpdateData updateData = this.updateData
		displayClass.currentTime = constant1
		System.Int32 currentFrame = this.currentFrame
		System.Single single = this.updateData.LocalControlledPosition.z
		displayClass.currentFrame = currentFrame
		System.Boolean particlesEnabled = this.particlesEnabled
		displayClass.updateData = updateData
		displayClass.particlesEnabled = particlesEnabled
		Unity.Collections.NativeArray`1<Unity.Mathematics.float4> frustumPlanes = this.updateData.FrustumPlanes
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.updateData.LocalControlledPosition.z = single
		displayClass.entityManager = entityManager
		displayClass.updateData.FrustumPlanes = frustumPlanes
		Unity.Collections.NativeList`1<ProjectM.Sequencer.VisualEffectOutput> visualEffects = this.visualEffects
		displayClass.visualEffects = visualEffects
		Unity.Collections.NativeList`1<ProjectM.Sequencer.LineRendererOutput> lineRenderers = this.lineRenderers
		displayClass.lineRenderers = lineRenderers
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ParticleOutput> particles = this.particles
		displayClass.particles = particles
		Unity.Collections.NativeList`1<Stunlock.Sequencer.SequenceAssetReference> particlePrefabsToWarmup = this.particlePrefabsToWarmup
		displayClass.particlePrefabsToWarmup = particlePrefabsToWarmup
		Unity.Collections.NativeList`1<ProjectM.Sequencer.AdditionalMaterialOutput> additionalMaterials = this.additionalMaterials
		displayClass.additionalMaterials = additionalMaterials
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<Stunlock.Sequencer.EventStateElement> runtime_eventStates = runtimes.runtime_eventStates
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Stunlock.Sequencer.SequenceInstance sequenceInstance = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Stunlock.Sequencer.SequenceAsset sequenceAsset = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.UpdatePresentationPostGraphSystem componentSystem, ProjectM.Sequencer.UpdatePresentationPostGraphSystem/<>c__DisplayClass15_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdatePresentationPostGraphSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass15_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity/ProjectM.Sequencer.RunWithoutJobSystem_00002307$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity <>c__DisplayClass_CanOutputEntity = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_CanOutputEntity>()
		return


