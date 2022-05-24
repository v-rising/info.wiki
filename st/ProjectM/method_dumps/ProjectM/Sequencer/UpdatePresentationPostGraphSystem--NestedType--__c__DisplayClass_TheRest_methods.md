Type: <>c__DisplayClass_TheRest


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Stunlock.Sequencer.SequenceInstance& sequenceInstance, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.EventStateElement>& eventStates, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>& blackBoardBuffer, Stunlock.Sequencer.SequenceAsset& sequenceAsset)
		ulong local6 = 0

		..ctor()

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		Stunlock.Sequencer.SequenceBlob value = .Value

		if ( > local6)

		    ProjectM.Sequencer.SoundEvent item = .Item

		    ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateSoundEvent()
		    local6 += 1
		endif
        

		if ( <= local6)
            goto INSN_18469CBC7
        endif

		ProjectM.Sequencer.VoiceEvent item2 = .Item

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateVoiceEvent()
		local6 += 1

		INSN_18469CBC7:

		if ( <= local6)
            goto INSN_18469CC0A
        endif

		ProjectM.Sequencer.VolumeProfileEvent item3 = .Item

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateVolumeProfile()
		local6 += 1

		INSN_18469CC0A:

		if ( <= local6)
            goto INSN_18469CC63
        endif
		Unity.Entities.EntityManager entityManager = this.entityManager

		ProjectM.Sequencer.MaterialPropertyEvent item4 = .Item

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateMaterialPropertyEvent()
		local6 += 1

		INSN_18469CC63:

		if (this.materialChangeEnabled == local6)
            goto INSN_18469CCC3
        endif

		if ( <= local6)
            goto INSN_18469CCC3
        endif
		Unity.Entities.EntityManager entityManager2 = this.entityManager

		ProjectM.Sequencer.MaterialChangeEvent item5 = .Item

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateMaterialChangeEvent()
		local6 += 1

		INSN_18469CCC3:

		if ( <= local6)
            goto INSN_18469CD10
        endif

		ProjectM.Sequencer.ZoomModifierEvent item6 = .Item

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem.UpdateZoomModifierEvent()
		local6 += 1

		INSN_18469CD10:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.UpdatePresentationPostGraphSystem/<>c__DisplayClass15_0& displayClass)
		Stunlock.Sequencer.UpdateData updateData = displayClass.updateData
		System.Single single = displayClass.updateData.LocalControlledPosition.z
		this.currentTime = constant1
		System.Int32 currentFrame = displayClass.currentFrame
		this.updateData = updateData
		this.currentFrame = currentFrame
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		Unity.Collections.NativeArray`1<Unity.Mathematics.float4> frustumPlanes = displayClass.updateData.FrustumPlanes
		this.entityManager = entityManager
		System.Boolean materialChangeEnabled = displayClass.materialChangeEnabled
		this.updateData.LocalControlledPosition.z = single
		this.materialChangeEnabled = materialChangeEnabled
		ProjectM.CameraTarget cameraTargetSingleton = displayClass.cameraTargetSingleton
		this.updateData.FrustumPlanes = frustumPlanes
		this.cameraTargetSingleton = cameraTargetSingleton
		Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundOutput> sounds = displayClass.sounds
		this.sounds = sounds
		Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundParameterOutput> soundParameters = displayClass.soundParameters
		this.soundParameters = soundParameters
		Unity.Collections.NativeList`1<ProjectM.Sequencer.VoiceEventOutput> voices = displayClass.voices
		this.voices = voices
		Unity.Collections.NativeList`1<ProjectM.Sequencer.VolumeProfileOutput> volumes = displayClass.volumes
		this.volumes = volumes
		Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialPropertySystem/Entry> materialProperties = displayClass.materialProperties
		this.materialProperties = materialProperties
		Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialChangeSystem/MaterialEntry> materialChanges = displayClass.materialChanges
		this.materialChanges = materialChanges
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ZoomModifier> zoomModifiers = displayClass.zoomModifiers
		this.zoomModifiers = zoomModifiers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest
	System.Void WriteToDisplayClass(ProjectM.Sequencer.UpdatePresentationPostGraphSystem/<>c__DisplayClass15_0& displayClass)
		Stunlock.Sequencer.UpdateData updateData = this.updateData
		System.Single single = this.updateData.LocalControlledPosition.z
		displayClass.currentTime = constant1
		System.Int32 currentFrame = this.currentFrame
		displayClass.updateData = updateData
		displayClass.currentFrame = currentFrame
		Unity.Entities.EntityManager entityManager = this.entityManager
		Unity.Collections.NativeArray`1<Unity.Mathematics.float4> frustumPlanes = this.updateData.FrustumPlanes
		displayClass.entityManager = entityManager
		System.Boolean materialChangeEnabled = this.materialChangeEnabled
		displayClass.updateData.LocalControlledPosition.z = single
		displayClass.materialChangeEnabled = materialChangeEnabled
		ProjectM.CameraTarget cameraTargetSingleton = this.cameraTargetSingleton
		displayClass.updateData.FrustumPlanes = frustumPlanes
		displayClass.cameraTargetSingleton = cameraTargetSingleton
		Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundOutput> sounds = this.sounds
		displayClass.sounds = sounds
		Unity.Collections.NativeList`1<ProjectM.Sequencer.SoundParameterOutput> soundParameters = this.soundParameters
		displayClass.soundParameters = soundParameters
		Unity.Collections.NativeList`1<ProjectM.Sequencer.VoiceEventOutput> voices = this.voices
		displayClass.voices = voices
		Unity.Collections.NativeList`1<ProjectM.Sequencer.VolumeProfileOutput> volumes = this.volumes
		displayClass.volumes = volumes
		Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialPropertySystem/Entry> materialProperties = this.materialProperties
		displayClass.materialProperties = materialProperties
		Unity.Collections.NativeList`1<ProjectM.Sequencer.MaterialChangeSystem/MaterialEntry> materialChanges = this.materialChanges
		displayClass.materialChanges = materialChanges
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ZoomModifier> zoomModifiers = this.zoomModifiers
		displayClass.zoomModifiers = zoomModifiers
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<Stunlock.Sequencer.EventStateElement> runtime_eventStates = runtimes.runtime_eventStates
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest/LambdaParameterValueProviders/Runtimes& runtimes)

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

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.UpdatePresentationPostGraphSystem componentSystem, ProjectM.Sequencer.UpdatePresentationPostGraphSystem/<>c__DisplayClass15_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdatePresentationPostGraphSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass15_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest/ProjectM.Sequencer.RunWithoutJobSystem_00002310$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest <>c__DisplayClass_TheRest = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.UpdatePresentationPostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_TheRest>()
		return


