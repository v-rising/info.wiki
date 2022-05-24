Type: ProjectM.UI.ServantInventorySubMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget
		ProjectM.UI.ServantInventorySubMenuMapper/<>c__DisplayClass24_0
		ProjectM.UI.ServantInventorySubMenuMapper/<>c__DisplayClass25_0
		ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Field: _SoundMapping
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _LocalPlayerQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ChangeNamePopup
		Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _ItemSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ArmorSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _GrimoireSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _WeaponSlotDatas
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _Menu
		Type: ProjectM.UI.ServantInventorySubMenu
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _MenuEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _Station
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _ServantPerkCollectionAccessor
		Type: SingletonAccessor`1<ProjectM.ServantPerkCollectionSingleton>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _ServantPerkCollectionEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: _SingletonEntityQuery_ServerTime_20
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_21
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x100
		Has Default: False

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C30940
		Ram Offset 0x180c31540
		Virtual Method Slot: 6

	Method: UpdateMenu:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C32070
		Ram Offset 0x180c32c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menu
			Type: ProjectM.UI.ServantInventorySubMenu
			Default Value: 
		Parameter 1:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C30BE0
		Ram Offset 0x180c317e0
		Virtual Method Slot: 7

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C30630
		Ram Offset 0x180c31230
		Virtual Method Slot: 5

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 9

	Method: HandleEditNameClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C300C0
		Ram Offset 0x180c30cc0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00C30CB0
		Ram Offset 0x180c318b0
		Virtual Method Slot: 13

	Method: GetItemCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00C2FBB0
		Ram Offset 0x180c307b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: itemSlotDatas
			Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
			Default Value: 
	Method: GetServantEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00C30040
		Ram Offset 0x180c30c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: SetBasicPerkInfo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C31170
		Ram Offset 0x180c31d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: perk
			Type: ProjectM.ManagedPerkData
			Default Value: 
		Parameter 1:
			Name: hasData
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: info
			Type: ProjectM.UI.ServantInventorySubMenu/BasicPerkInfo
			Default Value: 
	Method: GetConnectedStationEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00C2F9A0
		Ram Offset 0x180c305a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetInventoryFromMenu:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x00C2FB10
		Ram Offset 0x180c30710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTargetStationEntity:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00C300B0
		Ram Offset 0x180c30cb0
		Virtual Method Slot: 65535

	Method: GetLocalPlayerInventory:
		Accessibility: Private
		Return Type: ProjectM.Network.NetworkId
		File Offset 0x00C2FDB0
		Ram Offset 0x180c309b0
		Virtual Method Slot: 65535

	Method: GetLocalPlayer:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00C2FE20
		Ram Offset 0x180c30a20
		Virtual Method Slot: 65535

	Method: GetLocalUser:
		Accessibility: Private
		Return Type: Unity.Entities.Entity
		File Offset 0x00C2FF80
		Ram Offset 0x180c30b80
		Virtual Method Slot: 65535

	Method: TryGetLocalPlayer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00C31A60
		Ram Offset 0x180c32660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryAddEquipmentItem:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C31250
		Ram Offset 0x180c31e50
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
	Method: TryFindFactionPerk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00C31700
		Ram Offset 0x180c32300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unitEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.ManagedPerkData
			Default Value: 
	Method: TryFindBloodTypePerk:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00C31450
		Ram Offset 0x180c32050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unitEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.ManagedPerkData
			Default Value: 
	Method: TryGetUnitName:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00C31C30
		Ram Offset 0x180c32830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: unit
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: TryGetServantPortraitData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00C31B80
		Ram Offset 0x180c32780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: result
			Type: ProjectM.Portrait.ServantPortraitData
			Default Value: 
	Method: AnyInputFieldFocused:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00C2F950
		Ram Offset 0x180c30550
		Virtual Method Slot: 65535

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C2FA70
		Ram Offset 0x180c30670
		Virtual Method Slot: 14

		Parameter 0:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 1:
			Name: keyFlags
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 2:
			Name: analogFlags
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C323C0
		Ram Offset 0x180c32fc0
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__19_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C31CD0
		Ram Offset 0x180c328d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menuEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.ServantInventorySubMenu
			Default Value: 
	Method: <OnStartRunning>b__19_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C31CF0
		Ram Offset 0x180c328f0
		Virtual Method Slot: 65535

	Method: <UpdateMenu>b__20_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C32030
		Ram Offset 0x180c32c30
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C301A0
		Ram Offset 0x180c30da0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00C31D70
		Ram Offset 0x180c32970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00C31ED0
		Ram Offset 0x180c32ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 