Type: Node_GetFuelFromEntity


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_GetFuelFromEntity
	System.Void .ctor(System.String input, System.String output)

		base..ctor()
		this._InputName = input
		this._OutputName = output



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_GetFuelFromEntity
	System.Boolean IsNodeValid(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder)
		System.String _InputName = this._InputName

		System.Boolean boolean = blackboardBuilder.HasRegister(_InputName) //(String guid)

		if (boolean == False)
		    return boolean
		endif
        
		System.String _OutputName = this._OutputName

		System.Boolean boolean2 = blackboardBuilder.HasRegister(_OutputName) //(String guid)
		return boolean2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_GetFuelFromEntity
	System.Void Convert(Stunlock.Sequencer.BlackboardBuilder blackboardBuilder, Stunlock.Sequencer.GraphWriter& graphWriter)
		System.Int32 Position = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position) //(T value)
		System.Int32 Position2 = graphWriter.<Position>k__BackingField
		 += Position2
		graphWriter.<Position>k__BackingField = Write
		System.String _InputName = this._InputName

		System.Int32 registerIndex = blackboardBuilder.GetRegisterIndex(_InputName) //(String guid)
		System.Int32 Position3 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position3) //(T value)
		System.Int32 Position4 = graphWriter.<Position>k__BackingField
		 += Position4
		graphWriter.<Position>k__BackingField = Write
		System.String _OutputName = this._OutputName

		System.Int32 registerIndex2 = blackboardBuilder.GetRegisterIndex(_OutputName) //(String guid)
		registerIndex = registerIndex2
		System.Int32 Position5 = graphWriter.<Position>k__BackingField

		.Write<System.Int32>(Position5) //(T value)
		System.Int32 Position6 = graphWriter.<Position>k__BackingField
		 += Position6
		graphWriter.<Position>k__BackingField = Write
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Node_GetFuelFromEntity
	static System.Void Function(Stunlock.Sequencer.GraphReader& graphReader, Stunlock.Sequencer.Blackboard& blackboard, Unity.Entities.BufferFromEntity`1<ProjectM.InventoryBuffer> getInventoryBuffer, Unity.Entities.ComponentDataFromEntity`1<ProjectM.InventoryOwner> getInventoryOwner)
		ulong local4 = 0
		System.Int32 Position = graphReader.<Position>k__BackingField

		System.Int32 int32 = .Read<System.Int32>()
		graphReader.<Position>k__BackingField = Position

		System.Int32 int322 = .Read<System.Int32>()
		System.Int32 Position2 = graphReader.<Position>k__BackingField
		int322 += Position2
		graphReader.<Position>k__BackingField = int322

		Unity.Entities.Entity entity = .ReadRegister<Unity.Entities.Entity>(int32) //(Int32 registerIndex)

		System.Boolean boolean = getInventoryOwner.HasComponent(entity) //(Entity entity)

		if (boolean != False)
		    Unity.Entities.LookupCache m_Cache = getInventoryOwner.m_Cache
		      = getInventoryBuffer.

		    System.Boolean boolean2 = ProjectM.InventoryUtilities.TryGetInventory()

		    if (boolean2 != False)

		        System.Int32 itemAmount = ProjectM.InventoryUtilities.GetItemAmount()

		        T item = .Item
		        System.Int64 local25 = constant25 * 250
		    endif
            
		    System.Int64 local26 = 1

		    .WriteRegister<System.Single>(int322, local26) //(Int32 registerIndex, T value)
		    return


