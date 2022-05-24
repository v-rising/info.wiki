Type: Node_BoneFromEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_BoneFromEntity
	System.Void .ctor(System.String input, System.String outputPosition, System.String outputRotation, System.String requestIndex, Stunlock.Sequencer.HybridBoneEnum bone)

		base..ctor()
		this._InputName = input
		this._OutputPositionName = outputPosition
		this._OutputRotationName = outputRotation
		this._RequestIndexName = 0
		this._Bone = 0
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_BoneFromEntity
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputName = this._InputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputName) //(String guid)

		if (boolean == False)
		    return boolean
		endif
        
		System.String _OutputPositionName = this._OutputPositionName

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_OutputPositionName) //(String guid)

		if (boolean2 == False)
            goto INSN_183645483
        endif
		return True

		INSN_183645483:
		System.String _OutputRotationName = this._OutputRotationName

		System.Boolean boolean3 = .HasRegister(_OutputRotationName) //(String guid)
		return boolean3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_BoneFromEntity
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)

		if (constant1 == 0)
		endif
        
		System.String _OutputPositionName = this._OutputPositionName

		System.Boolean boolean = blackboardBuilder.HasRegister(_OutputPositionName) //(String guid)
		System.String _OutputRotationName = this._OutputRotationName

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_OutputRotationName) //(String guid)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		boolean2 += Position2
		graphWriter.<Position>k__BackingField = boolean2
		System.String _InputName = this._InputName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputName) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _RequestIndexName = this._RequestIndexName

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_RequestIndexName) //(String guid)
		registerIndex = registerIndex2
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		graphWriter.<Position>k__BackingField = Position5

		.Write<System.Int32>(Position5) //(T value)
		graphWriter.<Position>k__BackingField = Position5

		.Write<System.Boolean>(Position5) //(T value)
		graphWriter.<Position>k__BackingField = Position5

		if (boolean == False)
            goto INSN_183645111
        endif
		System.String _OutputPositionName2 = this._OutputPositionName

		System.Int32 registerIndex3 = blackboardBuilder.GetRegisterIndex(_OutputPositionName2) //(String guid)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position6) //(T value)
		graphWriter.<Position>k__BackingField = Position6

		INSN_183645111:

		.Write<System.Boolean>(Position6) //(T value)
		System.Int32 Position7 = graphWriter.<Position>k__BackingField
		 += Position7
		graphWriter.<Position>k__BackingField = Write

		if (boolean2 == False)
            goto INSN_1836451A1
        endif
		System.String _OutputRotationName2 = this._OutputRotationName

		System.Int32 registerIndex4 = blackboardBuilder.GetRegisterIndex(_OutputRotationName2) //(String guid)
		System.Int32 Position8 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position8) //(T value)
		System.Int32 Position9 = graphWriter.<Position>k__BackingField
		 += Position9
		graphWriter.<Position>k__BackingField = Write

		INSN_1836451A1:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_BoneFromEntity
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

		if (int323 != 0)

		    ..ctor(int323) //(T value)
		else
		    ulong local17 = 0
		endif
        

		if (int323 == 0)
            goto INSN_183645370
        endif

		..ctor(int323) //(T value)

		INSN_183645370:
		ulong local19 = 0

		Unity.Entities.Entity entity = .ReadRegister<Unity.Entities.Entity>(int32) //(Int32 registerIndex)

		ProjectM.Sequencer.BoneFromEntityHelper.Function()
		return


