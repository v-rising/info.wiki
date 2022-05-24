Type: ProjectM.ModificationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IPersistentSystemSerializer

	Field: <ModificationIDs>k__BackingField
		Type: ProjectM.ModificationIDs
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DetectModificationLeaksSystem
		Type: ProjectM.DetectModificationLeaksSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_ModificationIDs:
		Accessibility: Public
		Return Type: ProjectM.ModificationIDs
		File Offset 0x00D4CE10
		Ram Offset 0x180d4da10
		Virtual Method Slot: 65535

	Method: set_ModificationIDs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01D29D00
		Ram Offset 0x181d2a900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.ModificationIDs
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01D29B70
		Ram Offset 0x181d2a770
		Virtual Method Slot: 5

	Method: GetModificationStruct:
		Accessibility: Public
		Return Type: ProjectM.ModificationStructure
		File Offset 0x01D29B40
		Ram Offset 0x181d2a740
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01D29C00
		Ram Offset 0x181d2a800
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 13

	Method: ProjectM.IPersistentSystemSerializer.get_PersistentIdentifier:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x01D29C60
		Ram Offset 0x181d2a860
		Virtual Method Slot: 14

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D29C90
		Ram Offset 0x181d2a890
		Virtual Method Slot: 15

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D29AD0
		Ram Offset 0x181d2a6d0
		Virtual Method Slot: 16

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
