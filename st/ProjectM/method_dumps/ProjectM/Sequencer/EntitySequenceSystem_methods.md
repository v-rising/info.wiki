Type: EntitySequenceSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem
	System.Void OnCreate()
		ulong local1 = 0

		..ctor("Entity") //(String source)
		ulong local3 = 0
		this._InputEntity = local1
		this. = local1
		this._InputEntity.bytes.offset0016.byte0014 = local1
		this._InputEntity.bytes.offset0032.byte0014 = local1

		..ctor("Owner") //(String source)
		this._InputOwner = local3
		this. = local3
		this._InputOwner.bytes.offset0016.byte0014 = local3
		this._InputOwner.bytes.offset0032.byte0014 = local3

		..ctor("Position") //(String source)
		this._InputPosition = local3
		this. = local3
		this._InputPosition.bytes.offset0016.byte0014 = local3
		this._InputPosition.bytes.offset0032.byte0014 = local3

		..ctor("Rotation") //(String source)
		this._InputRotation = local3
		this. = local3
		ulong local9 = 0
		this._InputRotation.bytes.offset0016.byte0014 = local3
		this._InputRotation.bytes.offset0032.byte0014 = local3

		..ctor("BuffTarget") //(String source)
		this._InputBuffTarget = local3
		this. = local3
		this._InputBuffTarget.bytes.offset0016.byte0014 = local3
		this._InputBuffTarget.bytes.offset0032.byte0014 = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem
	System.Void OnUpdate()

		Unity.Entities.ComponentDataFromEntity`1<Stunlock.Sequencer.SequenceInput> componentDataFromEntity = .GetComponentDataFromEntity<Stunlock.Sequencer.SequenceInput>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.BufferFromEntity`1<Stunlock.Sequencer.BlackboardElement> bufferFromEntity = .GetBufferFromEntity<Stunlock.Sequencer.BlackboardElement>()
		  = bufferFromEntity.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity3 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity4 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity5 = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		Unity.Collections.FixedString64 _InputEntity = this._InputEntity
		  = this.
		System.Byte byte0014 = this._InputEntity.bytes.offset0016.byte0014
		System.Byte byte00142 = this._InputEntity.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputOwner = this._InputOwner
		  = this.
		System.Byte byte00143 = this._InputOwner.bytes.offset0016.byte0014
		System.Byte byte00144 = this._InputOwner.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputPosition = this._InputPosition
		  = this.
		System.Byte byte00145 = this._InputPosition.bytes.offset0016.byte0014
		System.Byte byte00146 = this._InputPosition.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputRotation = this._InputRotation
		  = this.
		System.Byte byte00147 = this._InputRotation.bytes.offset0016.byte0014
		System.Byte byte00148 = this._InputRotation.bytes.offset0032.byte0014
		Unity.Collections.FixedString64 _InputBuffTarget = this._InputBuffTarget
		  = this.
		System.Byte byte00149 = this._InputBuffTarget.bytes.offset0016.byte0014
		System.Byte byte001410 = this._InputBuffTarget.bytes.offset0032.byte0014

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local52 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant41 != 0)
            goto INSN_184A3A4D1
        endif

		.WriteToDisplayClass()
		return

		INSN_184A3A4D1:



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem
	static System.Boolean TryGetIndex(Unity.Entities.BlobArray`1<Stunlock.Sequencer.SequenceInputElement>& blackboardInput, Unity.Collections.FixedString64& inputName, System.Int32& index)
		ulong local3 = 0

		if ( > local3)

		    Stunlock.Sequencer.SequenceInputElement item = blackboardInput.Item

		    System.Boolean boolean = Unity.Collections.FixedString64.op_Equality()

		    if (boolean != False)
                goto INSN_184A3AB17
            endif
		    local3 += 1
		endif
        
		ulong local7 = 0
		return local7

		INSN_184A3AB17:

		Stunlock.Sequencer.SequenceInputElement item2 = blackboardInput.Item



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntitySequence>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Sequencer.EntitySequenceSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntitySequence>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.EntitySequenceSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00001C94$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


