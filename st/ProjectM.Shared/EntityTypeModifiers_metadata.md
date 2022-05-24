Type: ProjectM.EntityTypeModifiers:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: Human
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Undead
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Demon
		Type: System.Single
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Mechanical
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: Beast
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CastleObject
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: PlayerVampire
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BasicStructure
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ReinforcedStructure
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FortifiedStructure
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: StoneStructure
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SiegeAltar
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Wood
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Minerals
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: Vegetation
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LightArmor
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: VBlood
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Magic
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: Explosives
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MassiveResource
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Method: get_Default:
		Accessibility: Public
		Return Type: ProjectM.EntityTypeModifiers
		File Offset 0x02006A70
		Ram Offset 0x182007670
		Virtual Method Slot: 65535

	Method: GetModifier:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02006980
		Ram Offset 0x182007580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntityCategory
			Type: ProjectM.EntityCategory
			Default Value: 
		Parameter 1:
			Name: attackLevel
			Type: System.Single
			Default Value: 
	Method: GetMaterialModifier:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x02006900
		Ram Offset 0x182007500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetEntityCategory
			Type: ProjectM.EntityCategory
			Default Value: 