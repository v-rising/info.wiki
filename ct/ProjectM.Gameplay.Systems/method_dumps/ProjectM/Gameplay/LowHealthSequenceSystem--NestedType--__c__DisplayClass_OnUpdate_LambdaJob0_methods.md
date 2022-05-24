Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Health& health, ProjectM.LowHealthEffect& lowHealthEffect, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		System.Single value = health.Value
		ulong local7 = 0
		ulong local8 = 0
		System.UInt16 _Identifier = health.MaxHealth._Identifier

		[instruction error - managed method being called is null]
		System.Single lowHealthSequenceStartFactor = lowHealthEffect.LowHealthSequenceStartFactor
		ulong local12 = 0
		ProjectM.SequenceState lowHealthSequenceInstance = lowHealthEffect.LowHealthSequenceInstance

		[instruction error - managed method being called is null]
		ulong local15 = 0

		if (lowHealthSequenceStartFactor < value)

		    [instruction error - managed method being called is null]

		    if (_Identifier == constant12)
                goto INSN_181B375E4
            endif
		    EntityCommandBufferSafe commandBuffer = this.commandBuffer

		    ProjectM.Shared.DestroyUtility.Destroy()
		    ulong local20 = 0

		    [instruction error - managed method being called is null]

		    System.TimeSpan timeSpan = System.TimeSpan.FromTicks(_Identifier) //(Int64 value)
		else

		    [instruction error - managed method being called is null]

		    if (_Identifier != constant14)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = this.TryGetValue(_Identifier, local15) //(TKey key, TValue& item)

		        if (boolean != False)
		            EntityCommandBufferSafe commandBuffer2 = this.commandBuffer
		              = boolean.

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        endif
                
		        ProjectM.SequenceState lowHealthSequenceInstance2 = lowHealthEffect.LowHealthSequenceInstance
		        ulong local28 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (_Identifier == constant20)
                    goto INSN_181B375E4
                endif

		        Stunlock.Sequencer.SequenceInput item = .Item

		        Stunlock.Sequencer.SequenceInputBlob value2 = .Value

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		        ProjectM.SequenceState lowHealthSequenceInstance3 = lowHealthEffect.LowHealthSequenceInstance

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		    endif
            

		    .SetComponent<ProjectM.LowHealthEffect>()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.LowHealthSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.LowHealthSequenceSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.LowHealthEffect> runtime_lowHealthEffect = runtimes.runtime_lowHealthEffect
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Health health = .For(local5) //(Int32 i)

		    ProjectM.LowHealthEffect lowHealthEffect = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.LowHealthSequenceSystem componentSystem, ProjectM.Gameplay.LowHealthSequenceSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(LowHealthSequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInput> componentDataFromEntity = .GetComponentDataFromEntity<Stunlock.Sequencer.SequenceInput>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_SequenceInput_0 = constant12
		this._ComponentDataFromEntity_SequenceInput_0.m_Cache = m_Cache

		Unity.Entities.BufferFromEntity`1<Stunlock.Sequencer.BlackboardElement> bufferFromEntity = .GetBufferFromEntity<Stunlock.Sequencer.BlackboardElement>()
		  = bufferFromEntity.
		this._BufferFromEntity_BlackboardElement_1 = constant14
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.LowHealthSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


