Type: ProjectM.Network.InputCommandBufferElement:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Static Field: MAX_INPUT_COMMANDS
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 240

	Field: MovementInput
		Type: ProjectM.Network.CommandMovementInput
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RotationInput
		Type: ProjectM.Network.CommandRotationInput
		Offset in Defining Type: 0xC
		Has Default: False

	Field: RawInput
		Type: ProjectM.EntityInput
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ClientFrame
		Type: System.Int32
		Offset in Defining Type: 0x110
		Has Default: False

	Field: OriginalClientFrame
		Type: System.Int32
		Offset in Defining Type: 0x114
		Has Default: False

	Field: ServerFrame
		Type: System.Int32
		Offset in Defining Type: 0x118
		Has Default: False

	Field: EndTime
		Type: System.Double
		Offset in Defining Type: 0x120
		Has Default: False

	Field: DeltaTime
		Type: System.Single
		Offset in Defining Type: 0x128
		Has Default: False

	Field: TimeSinceCast
		Type: System.Single
		Offset in Defining Type: 0x12C
		Has Default: False

	Method: get_StartTime:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x033CBB70
		Ram Offset 0x1833ccd70
		Virtual Method Slot: 65535

	Method: SerializeReplay:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CB2E0
		Ram Offset 0x1833cc4e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBufferOut
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: command
			Type: ProjectM.Network.InputCommandBufferElement
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CB470
		Ram Offset 0x1833cc670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: command
			Type: ProjectM.Network.InputCommandBufferElement
			Default Value: 
	Method: SerializeAim:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CB150
		Ram Offset 0x1833cc350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
		Parameter 1:
			Name: lastCommand
			Type: ProjectM.Network.InputCommandBufferElement
			Default Value: 
	Method: DeserializeReplay:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CACF0
		Ram Offset 0x1833cbef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: command
			Type: ProjectM.Network.InputCommandBufferElement
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CAE30
		Ram Offset 0x1833cc030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: command
			Type: ProjectM.Network.InputCommandBufferElement
			Default Value: 
	Method: DeserializeAim:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CABB0
		Ram Offset 0x1833cbdb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
		Parameter 1:
			Name: command
			Type: ProjectM.Network.InputCommandBufferElement
			Default Value: 
	Method: ToString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x033CB870
		Ram Offset 0x1833cca70
		Virtual Method Slot: 3
