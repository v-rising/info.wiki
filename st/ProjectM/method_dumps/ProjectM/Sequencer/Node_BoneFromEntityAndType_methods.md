Type: Node_BoneFromEntityAndType


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_BoneFromEntityAndType
	System.Void .ctor(System.String inputEntity, System.String inputBone, System.String outputPosition, System.String outputRotation, System.String requestIndex)

		base..ctor()
		this._InputEntityName = inputEntity
		this._InputBoneName = inputBone
		this._OutputPositionName = outputPosition
		this._OutputRotationName = 0
		this._RequestIndexName = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_BoneFromEntityAndType
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputEntityName = this._InputEntityName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputEntityName) //(String guid)

		if (boolean == False)
		    return boolean
		endif
        
		System.String _OutputPositionName = this._OutputPositionName

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_OutputPositionName) //(String guid)

		if (boolean2 == False)
            goto INSN_184D11653
        endif
		return True

		INSN_184D11653:
		System.String _OutputRotationName = this._OutputRotationName

		System.Boolean boolean3 = .HasRegister(_OutputRotationName) //(String guid)
		return boolean3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_BoneFromEntityAndType
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.String _OutputPositionName = this._OutputPositionName

		System.Boolean boolean = blackboardBuilder.HasRegister(_OutputPositionName) //(String guid)
		System.String _OutputRotationName = this._OutputRotationName

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_OutputRotationName) //(String guid)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		boolean2 += Position2
		graphWriter.<Position>k__BackingField = boolean2
		System.String _InputEntityName = this._InputEntityName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputEntityName) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _InputBoneName = this._InputBoneName

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_InputBoneName) //(String guid)
		registerIndex = registerIndex2
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		System.String _RequestIndexName = this._RequestIndexName

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_RequestIndexName) //(String guid)
		registerIndex = registerIndex3
		System.Int32 Position7 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position7) //(T value)
		graphWriter.<Position>k__BackingField = Position7

		.Write<System.Boolean>(Position7) //(T value)
		graphWriter.<Position>k__BackingField = Position7

		if (boolean != False)
		    System.String _OutputPositionName2 = this._OutputPositionName

		    System.Int32 registerIndex4 = blackboardBuilder.GetRegisterIndex(_OutputPositionName2) //(String guid)
		    System.Int32 Position8 = graphWriter.<Position>k__BackingField

		    .Write<System.Int32>(Position8) //(T value)
		    graphWriter.<Position>k__BackingField = Position8
		endif
        
		boolean = boolean2

		.Write<System.Boolean>(Position7) //(T value)
		System.Int32 Position9 = graphWriter.<Position>k__BackingField
		 += Position9
		graphWriter.<Position>k__BackingField = Write

		if (boolean2 == False)
            goto INSN_184D11342
        endif
		System.String _OutputRotationName2 = this._OutputRotationName

		System.Int32 registerIndex5 = blackboardBuilder.GetRegisterIndex(_OutputRotationName2) //(String guid)
		System.Int32 Position10 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position10) //(T value)
		System.Int32 Position11 = graphWriter.<Position>k__BackingField
		 += Position11
		graphWriter.<Position>k__BackingField = Write

		INSN_184D11342:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_BoneFromEntityAndType
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard, Unity.Collections.NativeList`1<ProjectM.Hybrid.BoneRequest> boneRequests, Unity.Collections.NativeList`1<Unity.Transforms.LocalToWorld> boneResults, Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> getLocalToWorld, Stunlock.Sequencer.GraphPlaybackType playbackType)
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int323 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int323 += Position2
		graphReader.<Position>k__BackingField = int323

		Unity.Entities.Entity entity = .ReadRegister<Unity.Entities.Entity>(int32) //(Int32 registerIndex)

		Stunlock.Sequencer.HybridBoneEnum hybridBoneEnum = .ReadRegister<Stunlock.Sequencer.HybridBoneEnum>(int322) //(Int32 registerIndex)
		System.Int32 local20 = hybridBoneEnum.value__

		if (hybridBoneEnum != 0)
		    ulong local21 = 0
		    System.Int32 local22 = hybridBoneEnum.value__

		    ..ctor(local22) //(T value)
		else
		    ulong local23 = 0
		endif
        

		if (hybridBoneEnum == 0)
            goto INSN_184D11558
        endif
		System.Int32 local24 = hybridBoneEnum.value__

		..ctor(local24) //(T value)

		INSN_184D11558:

		ProjectM.Sequencer.BoneFromEntityHelper.Function()
		return


