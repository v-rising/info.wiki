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
		File Offset 0x00E1E1A0
		Ram Offset 0x180e1f3a0
		Virtual Method Slot: 65535

	Method: set_ModificationIDs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03864DC0
		Ram Offset 0x183865fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.ModificationIDs
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03864C30
		Ram Offset 0x183865e30
		Virtual Method Slot: 5

	Method: GetModificationStruct:
		Accessibility: Public
		Return Type: ProjectM.ModificationStructure
		File Offset 0x03864C00
		Ram Offset 0x183865e00
		Virtual Method Slot: 65535

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x03864CC0
		Ram Offset 0x183865ec0
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 13

	Method: ProjectM.IPersistentSystemSerializer.get_PersistentIdentifier:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x03864D20
		Ram Offset 0x183865f20
		Virtual Method Slot: 14

	Method: Serialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03864D50
		Ram Offset 0x183865f50
		Virtual Method Slot: 15

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferOut
			Default Value: 
	Method: Deserialize:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03864B90
		Ram Offset 0x183865d90
		Virtual Method Slot: 16

		Parameter 0:
			Name: netBuffer
			Type: Stunlock.Network.NetBufferIn
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
