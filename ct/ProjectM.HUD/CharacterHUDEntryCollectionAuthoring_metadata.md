Type: ProjectM.CharacterHUDEntryCollectionAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: BaseUnitEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BaseUnitNamedEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BaseUnitShortEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BloodTypeEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BossUnitEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CharacterEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x40
		Has Default: False

	Field: EliteUnitEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x48
		Has Default: False

	Field: EliteUnitNamedEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x50
		Has Default: False

	Field: VampireHunterEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x58
		Has Default: False

	Field: BaseUnitTraderEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x60
		Has Default: False

	Field: SiegeUnitEntry
		Type: ProjectM.UI.CharacterHUDEntry
		Offset in Defining Type: 0x68
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0270E550
		Ram Offset 0x18270f750
		Virtual Method Slot: 4

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
