Type: MissionServantEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		MissionServantEntry/Data

	Field: Parent_Empty
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x70
		Has Default: False

	Field: Parent_Assigned
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x78
		Has Default: False

	Field: Background_Normal
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x80
		Has Default: False

	Field: Background_Hovered
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Background_Selected
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x90
		Has Default: False

	Field: Background
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x98
		Has Default: False

	Field: RemoveButton
		Type: UnityEngine.UI.Button
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: Power
		Type: LocalizedText
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: PartyParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: PartyPower
		Type: LocalizedText
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: SuccessChance
		Type: LocalizedText
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: CurrentData
		Type: MissionServantEntry/Data
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: Prefab_MissionPerkEntry
		Type: MissionPerkEntry
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: Grid_MissionPerk
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x100
		Has Default: False

	Field: MissionPerkGroup
		Type: ProjectM.UI.GridSelectionGroup`2<MissionPerkEntry,MissionPerkEntry/Data>
		Offset in Defining Type: 0x108
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00829D40
		Ram Offset 0x18082a940
		Virtual Method Slot: 65535

	Method: RefreshData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00829E50
		Ram Offset 0x18082aa50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: MissionServantEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: MissionServantEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<MissionServantEntry, MissionServantEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D6050
		Ram Offset 0x1805d6c50
		Virtual Method Slot: 65535

	Method: <Awake>b__17_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082A160
		Ram Offset 0x18082ad60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: MissionPerkEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: MissionPerkEntry/Data
			Default Value: 