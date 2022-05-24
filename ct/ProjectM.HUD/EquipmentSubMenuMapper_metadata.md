Type: ProjectM.UI.EquipmentSubMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:

	Nested Types:
		ProjectM.UI.EquipmentSubMenuMapper/<>c__DisplayClass8_0

	Field: _ArmorSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _WeaponSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _CloakSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _HeadSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 7

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B804D0
		Ram Offset 0x182b816d0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B805D0
		Ram Offset 0x182b817d0
		Virtual Method Slot: 13

	Method: TryAddEquipmentItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B80710
		Ram Offset 0x182b81910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gridSelectionList
			Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: itemHash
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 4:
			Name: itemEntity
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 5:
			Name: slotTypeSprite
			Type: UnityEngine.Sprite
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B80F00
		Ram Offset 0x182b82100
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__8_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B80910
		Ram Offset 0x182b81b10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.EquipmentSubMenu
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
