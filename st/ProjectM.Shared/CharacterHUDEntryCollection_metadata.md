Type: ProjectM.CharacterHUDEntryCollection:
	Base Class: 
		System.Object

	Interfaces:
		Unity.Entities.IComponentData
		System.ICloneable

	Static Field: EntryTypeCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 12

	Field: CharacterEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x10
		Has Default: False

	Field: BaseUnitEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BaseUnitNamedEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BaseUnitShortEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BloodTypeEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BossUnitEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x38
		Has Default: False

	Field: EliteUnitEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x40
		Has Default: False

	Field: EliteUnitNamedEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x48
		Has Default: False

	Field: VampireHunterEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x50
		Has Default: False

	Field: BaseUnitTraderEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x58
		Has Default: False

	Field: SiegeUnitEntry
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x60
		Has Default: False

	Method: System.ICloneable.Clone:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x00000400
		Ram Offset 0x180001000
		Virtual Method Slot: 4

	Method: GetCharacterHUD:
		Accessibility: Public
		Return Type: UnityEngine.GameObject
		File Offset 0x00FBF970
		Ram Offset 0x180fc0570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entryType
			Type: ProjectM.CharacterHUDEntryType
			Default Value: 
	Method: IsElite:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FBFAD0
		Ram Offset 0x180fc06d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entryType
			Type: ProjectM.CharacterHUDEntryType
			Default Value: 
	Method: IsVBlood:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00FBFAF0
		Ram Offset 0x180fc06f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entryType
			Type: ProjectM.CharacterHUDEntryType
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 65535
