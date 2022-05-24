Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Stunlock.Sequencer.SequenceInstance& sequenceInstance, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.EventStateElement>& eventStates, Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>& blackBoardBuffer, Stunlock.Sequencer.SequenceAsset& sequenceAsset)
		ulong local6 = 0

		Unity.Entities.DynamicBuffer`1<System.Byte> dynamicBuffer = .Reinterpret<System.Byte>()

		Unity.Collections.NativeArray`1<T> nativeArray = .AsNativeArray()

		..ctor()

		System.Byte* elementPointer = Unity.Entities.BufferHeader.GetElementPointer()

		Stunlock.Sequencer.SequenceBlob value = .Value

		if ( > local6)

		    ProjectM.Sequencer.ScreenShakeEvent item = .Item

		    ProjectM.Sequencer.UpdatePostGraphSystem.UpdateScreenShakeEvent()
		    local6 += 1
		endif
        

		if ( <= local6)
            goto INSN_18187B4C5
        endif

		ProjectM.Sequencer.AnimatorParameterEvent item2 = .Item

		ProjectM.Sequencer.UpdatePostGraphSystem.UpdateAnimationParameterNode()
		local6 += 1

		INSN_18187B4C5:

		if ( <= local6)
            goto INSN_18187B4FF
        endif
		Unity.Entities.EntityManager entityManager = this.entityManager

		ProjectM.Sequencer.AnimationEvent item3 = .Item

		ProjectM.Sequencer.UpdatePostGraphSystem.UpdateAnimationNode()
		local6 += 1

		INSN_18187B4FF:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.UpdatePostGraphSystem/<>c__DisplayClass4_0& displayClass)
		Stunlock.Sequencer.UpdateData updateData = displayClass.updateData
		this.currentTime = constant1
		System.Int32 currentFrame = displayClass.currentFrame
		System.Single single = displayClass.updateData.LocalControlledPosition.z
		this.currentFrame = currentFrame
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.updateData = updateData
		this.entityManager = entityManager
		Unity.Collections.NativeArray`1<Unity.Mathematics.float4> frustumPlanes = displayClass.updateData.FrustumPlanes
		this.updateData.LocalControlledPosition.z = single
		this.updateData.FrustumPlanes = frustumPlanes
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ScreenShakeOutput> screenShakesOutputs = displayClass.screenShakesOutputs
		this.screenShakesOutputs = screenShakesOutputs
		Unity.Collections.NativeList`1<ProjectM.Sequencer.AnimatorParameterSystem/Entry> animatorParameterEntries = displayClass.animatorParameterEntries
		this.animatorParameterEntries = animatorParameterEntries
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Sequencer.UpdatePostGraphSystem/<>c__DisplayClass4_0& displayClass)
		Stunlock.Sequencer.UpdateData updateData = this.updateData
		displayClass.currentTime = constant1
		System.Int32 currentFrame = this.currentFrame
		System.Single single = this.updateData.LocalControlledPosition.z
		displayClass.currentFrame = currentFrame
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.updateData = updateData
		displayClass.entityManager = entityManager
		Unity.Collections.NativeArray`1<Unity.Mathematics.float4> frustumPlanes = this.updateData.FrustumPlanes
		displayClass.updateData.LocalControlledPosition.z = single
		displayClass.updateData.FrustumPlanes = frustumPlanes
		Unity.Collections.NativeList`1<ProjectM.Sequencer.ScreenShakeOutput> screenShakesOutputs = this.screenShakesOutputs
		displayClass.screenShakesOutputs = screenShakesOutputs
		Unity.Collections.NativeList`1<ProjectM.Sequencer.AnimatorParameterSystem/Entry> animatorParameterEntries = this.animatorParameterEntries
		displayClass.animatorParameterEntries = animatorParameterEntries
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<Stunlock.Sequencer.EventStateElement> runtime_eventStates = runtimes.runtime_eventStates
		  = runtimes.
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local6) //(Int32 i)

		    Stunlock.Sequencer.SequenceInstance sequenceInstance = .For(local6) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    Stunlock.Sequencer.SequenceAsset sequenceAsset = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.UpdatePostGraphSystem componentSystem, ProjectM.Sequencer.UpdatePostGraphSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(UpdatePostGraphSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Sequencer.RunWithoutJobSystem_000022D8$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.UpdatePostGraphSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


