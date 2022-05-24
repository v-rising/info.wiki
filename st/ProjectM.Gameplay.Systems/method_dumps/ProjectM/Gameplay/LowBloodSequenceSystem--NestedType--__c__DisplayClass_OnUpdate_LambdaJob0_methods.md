Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Blood& blood, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local5 = 0
		System.UInt16 _Identifier = blood.MaxBlood._Identifier

		[instruction error - managed method being called is null]
		ProjectM.SequenceState lowBloodSequenceInstance = blood.LowBloodSequenceInstance
		ulong local9 = 0
		System.Single lowBloodSequenceStartFactor = blood.LowBloodSequenceStartFactor

		[instruction error - managed method being called is null]
		ulong local15 = 0

		if (lowBloodSequenceStartFactor < constant11)

		    [instruction error - managed method being called is null]

		    if (_Identifier == constant13)
                goto INSN_18065A17E
            endif
		    EntityCommandBufferSafe commandBuffer = this.commandBuffer

		    ProjectM.Shared.DestroyUtility.Destroy()
		    ulong local20 = 0

		    [instruction error - managed method being called is null]

		    System.TimeSpan timeSpan = System.TimeSpan.FromTicks(_Identifier) //(Int64 value)
		else

		    [instruction error - managed method being called is null]

		    if (_Identifier != constant15)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = this.TryGetValue(_Identifier, local15) //(TKey key, TValue& item)

		        if (boolean != False)
		              = translation.
		            EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        endif
                
		        ProjectM.SequenceState lowBloodSequenceInstance2 = blood.LowBloodSequenceInstance
		        ulong local29 = 0

		        [instruction error - managed method being called is null]

		        [instruction error - managed method being called is null]

		        if (_Identifier == constant22)
                    goto INSN_18065A17E
                endif

		        Stunlock.Sequencer.SequenceInput item = .Item

		        Stunlock.Sequencer.SequenceInputBlob value = .Value

		        Unity.Entities.DynamicBuffer`1<T> item2 = .Item
		        ProjectM.SequenceState lowBloodSequenceInstance3 = blood.LowBloodSequenceInstance

		        Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		          = fixedString64.
		        System.Byte byte0014 = fixedString64.bytes.offset0016.byte0014

		        ProjectM.SequenceStateExtensions.SetBlackboardInput<System.Single>()
		    endif
            

		    .SetComponent<ProjectM.Blood>()
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.LowBloodSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.LowBloodSequenceSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Blood blood = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.LowBloodSequenceSystem componentSystem, ProjectM.Gameplay.LowBloodSequenceSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(LowBloodSequenceSystem componentSystem)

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

	Declaring Type: ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.LowBloodSequenceSystem/ProjectM.Gameplay.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


