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
		File Offset 0x018A5310
		Ram Offset 0x1818a5f10
		Virtual Method Slot: 65535

	Method: SerializeReplay:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A4A80
		Ram Offset 0x1818a5680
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
		File Offset 0x018A4C10
		Ram Offset 0x1818a5810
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
		File Offset 0x018A48F0
		Ram Offset 0x1818a54f0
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
		File Offset 0x018A4490
		Ram Offset 0x1818a5090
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
		File Offset 0x018A45D0
		Ram Offset 0x1818a51d0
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
		File Offset 0x018A4350
		Ram Offset 0x1818a4f50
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
		File Offset 0x018A5010
		Ram Offset 0x1818a5c10
		Virtual Method Slot: 3
