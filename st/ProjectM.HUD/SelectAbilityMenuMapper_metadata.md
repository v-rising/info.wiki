Type: ProjectM.UI.SelectAbilityMenuMapper:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_0
		ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_1
		ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass20_2
		ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass25_0
		ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass26_0
		ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass27_0
		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_OnStartRunning_LambdaJob0
		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateVampirePowers_LambdaJob0
		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0
		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob0
		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateAbilities_LambdaJob1

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _Menu
		Type: ProjectM.UI.SelectAbilityMenu
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _SelectAbilityTab
		Type: ProjectM.UI.SelectAbilityTab
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _SelectShapeshiftTab
		Type: ProjectM.UI.SelectShapeshiftTab
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SelectEmoteTab
		Type: ProjectM.UI.SelectEmoteTab
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _BasicVBloodAbilityEntriesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _UpperBasicVBloodAbilityEntriesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _LowerBasicVBloodAbilityEntriesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _TravelVBloodAbilityEntriesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _UltimateVBloodAbilityEntriesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _SelectedVBloodAbilitiesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodAbilityEntry/Data>
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _BasicVampirePowersCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data>
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _OtherVampirePowersCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data>
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _SelectedVampirePowersCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodShapeshiftEntry/Data>
		Offset in Defining Type: 0x98
		Has Default: False

	Field: _BasicEmotesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry/Data>
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _SelectedEmotesCache
		Type: System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry/Data>
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: <>OnStartRunning_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: <>UpdateVampirePowers_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: <>UpdateVampirePowers_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: <>UpdateEmotes_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: <>UpdateEmotes_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: <>UpdateAbilities_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: <>UpdateAbilities_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x108
		Has Default: False

	Field: <>UpdateAbilities_LambdaJob1_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x110
		Has Default: False

	Field: <>UpdateAbilities_LambdaJob1_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x120
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0168B4B0
		Ram Offset 0x18168c0b0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0168B600
		Ram Offset 0x18168c200
		Virtual Method Slot: 6

	Method: InitializeMenu:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0168A600
		Ram Offset 0x18168b200
		Virtual Method Slot: 65535

		Parameter 0:
			Name: menu
			Type: ProjectM.UI.SelectAbilityMenu
			Default Value: 
	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0082C800
		Ram Offset 0x18082d400
		Virtual Method Slot: 7

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C3FE70
		Ram Offset 0x180c40a70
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
		File Offset 0x0168A5A0
		Ram Offset 0x18168b1a0
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0168B7C0
		Ram Offset 0x18168c3c0
		Virtual Method Slot: 13

	Method: UpdateVampirePowers:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0168FEA0
		Ram Offset 0x181690aa0
		Virtual Method Slot: 65535

	Method: UpdateEmotes:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0168E9E0
		Ram Offset 0x18168f5e0
		Virtual Method Slot: 65535

	Method: UpdateAbilities:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0168C660
		Ram Offset 0x18168d260
		Virtual Method Slot: 65535

	Method: SortUnlockedVBloodAbilities:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0168BBE0
		Ram Offset 0x18168c7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: ProjectM.UI.VBloodAbilityEntry/Data
			Default Value: 
		Parameter 1:
			Name: y
			Type: ProjectM.UI.VBloodAbilityEntry/Data
			Default Value: 
	Method: SortUnlockedVampirePowers:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0168BAB0
		Ram Offset 0x18168c6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: ProjectM.UI.VBloodShapeshiftEntry/Data
			Default Value: 
		Parameter 1:
			Name: y
			Type: ProjectM.UI.VBloodShapeshiftEntry/Data
			Default Value: 
	Method: SortEmotes:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x0168BAB0
		Ram Offset 0x18168c6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: x
			Type: ProjectM.UI.VBloodEmoteEntry/Data
			Default Value: 
		Parameter 1:
			Name: y
			Type: ProjectM.UI.VBloodEmoteEntry/Data
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01691750
		Ram Offset 0x181692350
		Virtual Method Slot: 65535

	Method: <OnStartRunning>b__19_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0168BD70
		Ram Offset 0x18168c970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: menu
			Type: ProjectM.UI.SelectAbilityMenu
			Default Value: 
	Method: <InitializeMenu>b__20_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0168BD30
		Ram Offset 0x18168c930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: abilityIndex
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: abilityId
			Type: ProjectM.PrefabGUID
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0168AAB0
		Ram Offset 0x18168b6b0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnStartRunning_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0168BE00
		Ram Offset 0x18168ca00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateVampirePowers_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0168C490
		Ram Offset 0x18168d090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateEmotes_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0168C2C0
		Ram Offset 0x18168cec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateAbilities_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0168BF60
		Ram Offset 0x18168cb60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: <>GetEntityQuery_ForUpdateAbilities_LambdaJob1_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0168C130
		Ram Offset 0x18168cd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 