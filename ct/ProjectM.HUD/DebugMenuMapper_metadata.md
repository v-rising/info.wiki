Type: ProjectM.UI.DebugMenuMapper:
	Base Class: 
		Unity.Entities.ComponentSystem

	Interfaces:
		ProjectM.IInputContext

	Nested Types:
		ProjectM.UI.DebugMenuMapper/<>c
		ProjectM.UI.DebugMenuMapper/<>c__DisplayClass41_0
		ProjectM.UI.DebugMenuMapper/<>c__DisplayClass43_0

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _InputSystem
		Type: ProjectM.InputSystem
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _CurrentTab
		Type: ProjectM.UI.DebugTab
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _DebugMenu
		Type: ProjectM.UI.DebugMenu
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _ButtonCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuTabButton>
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _MenuItemCache
		Type: StunShared.UI.UI_Cache`1<ProjectM.UI.DebugMenuItem>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _AmbienceVca
		Type: FMOD.Studio.VCA
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _MusicVca
		Type: FMOD.Studio.VCA
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _SoundEffectsVca
		Type: FMOD.Studio.VCA
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _VoiceOverVca
		Type: FMOD.Studio.VCA
		Offset in Defining Type: 0x80
		Has Default: False

	Method: GetConsumedInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E0D250
		Ram Offset 0x181e0e450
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 15

		Parameter 0:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02DA16B0
		Ram Offset 0x182da28b0
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02DA17C0
		Ram Offset 0x182da29c0
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x01E02070
		Ram Offset 0x181e03270
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02DA1B40
		Ram Offset 0x182da2d40
		Virtual Method Slot: 13

	Method: DrawCurrentTab:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B930
		Ram Offset 0x182d9cb30
		Virtual Method Slot: 65535

	Method: StartTab:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA36C0
		Ram Offset 0x182da48c0
		Virtual Method Slot: 65535

	Method: EndTab:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9C090
		Ram Offset 0x182d9d290
		Virtual Method Slot: 65535

	Method: InitMenuItems:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9DB30
		Ram Offset 0x182d9ed30
		Virtual Method Slot: 65535

	Method: InitTabButtons:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9DB50
		Ram Offset 0x182d9ed50
		Virtual Method Slot: 65535

	Method: InitializeTabButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA1250
		Ram Offset 0x182da2450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buttonText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onButtonClick
			Type: UnityEngine.Events.UnityAction
			Default Value: 
	Method: SetCurrentTab:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA1FF0
		Ram Offset 0x182da31f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tabValue
			Type: ProjectM.UI.DebugTab
			Default Value: 
	Method: InitTab_General:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9EE80
		Ram Offset 0x182da0080
		Virtual Method Slot: 65535

	Method: InitTab_Graphics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9F7E0
		Ram Offset 0x182da09e0
		Virtual Method Slot: 65535

	Method: InitTab_GraphicsII:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9F760
		Ram Offset 0x182da0960
		Virtual Method Slot: 65535

	Method: InitTab_Audio:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9E4B0
		Ram Offset 0x182d9f6b0
		Virtual Method Slot: 65535

	Method: InitTab_AI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9DF00
		Ram Offset 0x182d9f100
		Virtual Method Slot: 65535

	Method: InitTab_HUD:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9FD90
		Ram Offset 0x182da0f90
		Virtual Method Slot: 65535

	Method: InitTab_Progression:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA0E80
		Ram Offset 0x182da2080
		Virtual Method Slot: 65535

	Method: InitTab_BugReporting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9E570
		Ram Offset 0x182d9f770
		Virtual Method Slot: 65535

	Method: InitTab_Build:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9E870
		Ram Offset 0x182d9fa70
		Virtual Method Slot: 65535

	Method: InitTab_Other:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA0720
		Ram Offset 0x182da1920
		Virtual Method Slot: 65535

	Method: AddSpacing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9A110
		Ram Offset 0x182d9b310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: height
			Type: System.Single
			Default Value: 
	Method: AddHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D99D40
		Ram Offset 0x182d9af40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: fontSize
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: marginBottom
			Type: System.Single
			Default Value: 15
	Method: AddInputField:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D99E70
		Ram Offset 0x182d9b070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onInputSubmitted
			Type: UnityEngine.Events.UnityAction`1<System.String>
			Default Value: 
		Parameter 2:
			Name: getInitialValueFunc
			Type: System.Func`1<System.String>
			Default Value: 
		Parameter 3:
			Name: contentType
			Type: TMPro.TMP_InputField/ContentType
			Default Value: 0
		Parameter 4:
			Name: placeholderText
			Type: System.String
			Default Value: 
	Method: AddButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D99960
		Ram Offset 0x182d9ab60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: buttonText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onButtonClick
			Type: UnityEngine.Events.UnityAction
			Default Value: 
	Method: AddButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D997E0
		Ram Offset 0x182d9a9e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: buttonText
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: onButtonClick
			Type: UnityEngine.Events.UnityAction
			Default Value: 
	Method: AddSlider:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D99F20
		Ram Offset 0x182d9b120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: minValue
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxValue
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: initialValue
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: onValueChanged
			Type: UnityEngine.Events.UnityAction`1<System.Single>
			Default Value: 
	Method: AddCheckBox:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D99C90
		Ram Offset 0x182d9ae90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: headerText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: checkBoxText
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: onValueChanged
			Type: UnityEngine.Events.UnityAction`1<System.Boolean>
			Default Value: 
		Parameter 3:
			Name: getInitialValue
			Type: System.Func`1<System.Boolean>
			Default Value: 
	Method: AddCheckBox:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D99AB0
		Ram Offset 0x182d9acb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: checkBoxText
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: onValueChanged
			Type: UnityEngine.Events.UnityAction`1<System.Boolean>
			Default Value: 
		Parameter 2:
			Name: getInitialValueFunc
			Type: System.Func`1<System.Boolean>
			Default Value: 
	Method: GetDebugMenu:
		Accessibility: Private
		Return Type: ProjectM.UI.DebugMenu
		File Offset 0x02D9C510
		Ram Offset 0x182d9d710
		Virtual Method Slot: 65535

	Method: GetLocalPlayerTeamIdString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x02D9CBA0
		Ram Offset 0x182d9dda0
		Virtual Method Slot: 65535

	Method: GetLocalPlayerTeamId:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02D9CD60
		Ram Offset 0x182d9df60
		Virtual Method Slot: 65535

	Method: TryGetLocalUser:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02DA3A10
		Ram Offset 0x182da4c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTabElement:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D890
		Ram Offset 0x182d9ea90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.DebugMenuItem
			Default Value: 
	Method: TeamId_OnInputSubmitted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA38D0
		Ram Offset 0x182da4ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
	Method: ShowCollision_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2AF0
		Ram Offset 0x182da3cf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowPlacement_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA32C0
		Ram Offset 0x182da44c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowLineOfSight_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2FC0
		Ram Offset 0x182da41c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowCollisionState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D240
		Ram Offset 0x182d9e440
		Virtual Method Slot: 65535

	Method: GetShowPlacementState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D560
		Ram Offset 0x182d9e760
		Virtual Method Slot: 65535

	Method: TakeControl_OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3800
		Ram Offset 0x182da4a00
		Virtual Method Slot: 65535

	Method: ShowPhysicsColliders_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3150
		Ram Offset 0x182da4350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetPhysicsCollidersState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CF50
		Ram Offset 0x182d9e150
		Virtual Method Slot: 65535

	Method: HighCastleRoofsEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9D940
		Ram Offset 0x182d9eb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: LinnCastleRoofsEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA14D0
		Ram Offset 0x182da26d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowFluffData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2CF0
		Ram Offset 0x182da3ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowFluffDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D340
		Ram Offset 0x182d9e540
		Virtual Method Slot: 65535

	Method: EnableBuildGridData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9BE30
		Ram Offset 0x182d9d030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowTerrainHeightDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D6B0
		Ram Offset 0x182d9e8b0
		Virtual Method Slot: 65535

	Method: ShowGameplayHeightData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2ED0
		Ram Offset 0x182da40d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowGameplayHeightDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D490
		Ram Offset 0x182d9e690
		Virtual Method Slot: 65535

	Method: ShowTerrainBaseHeightData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA33D0
		Ram Offset 0x182da45d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowTerrainBaseHeightDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D5E0
		Ram Offset 0x182d9e7e0
		Virtual Method Slot: 65535

	Method: ShowGameplayBaseHeightData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2DE0
		Ram Offset 0x182da3fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowGameplayBaseHeightDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D3C0
		Ram Offset 0x182d9e5c0
		Virtual Method Slot: 65535

	Method: ShowControllableAreas_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2C00
		Ram Offset 0x182da3e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowControllableAreasState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D2C0
		Ram Offset 0x182d9e4c0
		Virtual Method Slot: 65535

	Method: GetLineOfSightState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CB30
		Ram Offset 0x182d9dd30
		Virtual Method Slot: 65535

	Method: SetLineOfSight_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA22F0
		Ram Offset 0x182da34f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetEnableFluffState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C840
		Ram Offset 0x182d9da40
		Virtual Method Slot: 65535

	Method: EnableFluff_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9BF20
		Ram Offset 0x182d9d120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: UnloadClientChunks_OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3D40
		Ram Offset 0x182da4f40
		Virtual Method Slot: 65535

	Method: GetFadeOutEnabledState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C8B0
		Ram Offset 0x182d9dab0
		Virtual Method Slot: 65535

	Method: FadeOutEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9C0E0
		Ram Offset 0x182d9d2e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: HitEffectsEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9DA30
		Ram Offset 0x182d9ec30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetForceRainEnabledState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C8F0
		Ram Offset 0x182d9daf0
		Virtual Method Slot: 65535

	Method: ForceRainEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9C250
		Ram Offset 0x182d9d450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetAimPreviewsEnabledState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C340
		Ram Offset 0x182d9d540
		Virtual Method Slot: 65535

	Method: AimPreviewsEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9A1C0
		Ram Offset 0x182d9b3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetMaterialChangesEnabledState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CF00
		Ram Offset 0x182d9e100
		Virtual Method Slot: 65535

	Method: MaterialChangesEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA15C0
		Ram Offset 0x182da27c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: AllProgressionUnlocked_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9A2B0
		Ram Offset 0x182d9b4b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: RevealMap_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA1EE0
		Ram Offset 0x182da30e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowTerrainHeightData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA34C0
		Ram Offset 0x182da46c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: Invulnerable_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA1310
		Ram Offset 0x182da2510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DebugView_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9AFD0
		Ram Offset 0x182d9c1d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: BuildCosts_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9A3A0
		Ram Offset 0x182d9b5a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DisableTutorial_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B750
		Ram Offset 0x182d9c950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DisableCooldowns_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B1D0
		Ram Offset 0x182d9c3d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: SunDamageDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3710
		Ram Offset 0x182da4910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DurabilityDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9BD40
		Ram Offset 0x182d9cf40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DrainBloodDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B840
		Ram Offset 0x182d9ca40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: BuildingAreaRestrictionDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9A490
		Ram Offset 0x182d9b690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: BuildingPlacementRestrictionsDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9A760
		Ram Offset 0x182d9b960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: BuildingFloorTerritoryDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9A670
		Ram Offset 0x182d9b870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: CastleHeartBloodEssenceDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9A940
		Ram Offset 0x182d9bb40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: CastleBuildingLimitsDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9A850
		Ram Offset 0x182d9ba50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: BuildingEnableDebugging_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9A580
		Ram Offset 0x182d9b780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DropsDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9BB00
		Ram Offset 0x182d9cd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: UnlockAllWaypoints_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3E10
		Ram Offset 0x182da5010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetDebugViewEnabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C6C0
		Ram Offset 0x182d9d8c0
		Virtual Method Slot: 65535

	Method: GetShowBuildGridDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D1E0
		Ram Offset 0x182d9e3e0
		Virtual Method Slot: 65535

	Method: GetBuildCostsDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C3D0
		Ram Offset 0x182d9d5d0
		Virtual Method Slot: 65535

	Method: GetTutorialPopupDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D8F0
		Ram Offset 0x182d9eaf0
		Virtual Method Slot: 65535

	Method: GetAllProgressionUnlocked:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C390
		Ram Offset 0x182d9d590
		Virtual Method Slot: 65535

	Method: GetRevealedMap:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D070
		Ram Offset 0x182d9e270
		Virtual Method Slot: 65535

	Method: GetDisableCooldowns:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C750
		Ram Offset 0x182d9d950
		Virtual Method Slot: 65535

	Method: GetPlayersInvulnerabilityEnabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D050
		Ram Offset 0x182d9e250
		Virtual Method Slot: 65535

	Method: GetSunDamageDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D870
		Ram Offset 0x182d9ea70
		Virtual Method Slot: 65535

	Method: GetDurabilityDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C820
		Ram Offset 0x182d9da20
		Virtual Method Slot: 65535

	Method: GetDrainBloodDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C7D0
		Ram Offset 0x182d9d9d0
		Virtual Method Slot: 65535

	Method: GetBuildingAreaRestrictionDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C3F0
		Ram Offset 0x182d9d5f0
		Virtual Method Slot: 65535

	Method: GetPlacementRestrictionsDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D020
		Ram Offset 0x182d9e220
		Virtual Method Slot: 65535

	Method: GetBuildingFloorTerritoryDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C450
		Ram Offset 0x182d9d650
		Virtual Method Slot: 65535

	Method: GetCastleHeartBloodEssenceDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C4B0
		Ram Offset 0x182d9d6b0
		Virtual Method Slot: 65535

	Method: GetCastleBuildingLimitsDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C480
		Ram Offset 0x182d9d680
		Virtual Method Slot: 65535

	Method: GetBuildingEnableDebugging:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C420
		Ram Offset 0x182d9d620
		Virtual Method Slot: 65535

	Method: GetDropsDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C7F0
		Ram Offset 0x182d9d9f0
		Virtual Method Slot: 65535

	Method: GetAllWaypointsUnlocked:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C3B0
		Ram Offset 0x182d9d5b0
		Virtual Method Slot: 65535

	Method: GetHitEffectsEnabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C960
		Ram Offset 0x182d9db60
		Virtual Method Slot: 65535

	Method: GetHighCastleRoofsEnabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C930
		Ram Offset 0x182d9db30
		Virtual Method Slot: 65535

	Method: GetLinnCastleRoofsEnabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CB70
		Ram Offset 0x182d9dd70
		Virtual Method Slot: 65535

	Method: SetDayButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2220
		Ram Offset 0x182da3420
		Virtual Method Slot: 65535

	Method: SetNightButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA23E0
		Ram Offset 0x182da35e0
		Virtual Method Slot: 65535

	Method: GetDayNightCycleDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C4E0
		Ram Offset 0x182d9d6e0
		Virtual Method Slot: 65535

	Method: DayNightCycleDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9AE40
		Ram Offset 0x182d9c040
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetUseDeathSequencesInsteadOfRagdolls:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D910
		Ram Offset 0x182d9eb10
		Virtual Method Slot: 65535

	Method: GetDisableDynamicClouds:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C770
		Ram Offset 0x182d9d970
		Virtual Method Slot: 65535

	Method: UseDeathSequencesInsteadOfRagdolls_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA4170
		Ram Offset 0x182da5370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DisableDynamicClouds_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B2C0
		Ram Offset 0x182d9c4c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetDisableNpcsState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C7A0
		Ram Offset 0x182d9d9a0
		Virtual Method Slot: 65535

	Method: DisableNpcs_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B640
		Ram Offset 0x182d9c840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetDisableAggroState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C720
		Ram Offset 0x182d9d920
		Virtual Method Slot: 65535

	Method: DisableAggro_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B0C0
		Ram Offset 0x182d9c2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowAiPaths:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D130
		Ram Offset 0x182d9e330
		Virtual Method Slot: 65535

	Method: ShowAiPaths_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2740
		Ram Offset 0x182da3940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowWorldPaths:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D780
		Ram Offset 0x182d9e980
		Virtual Method Slot: 65535

	Method: ShowWorldPaths_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA35B0
		Ram Offset 0x182da47b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowAiDistances:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D0F0
		Ram Offset 0x182d9e2f0
		Virtual Method Slot: 65535

	Method: ShowAiDistances_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2630
		Ram Offset 0x182da3830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowAiStateInfo:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D170
		Ram Offset 0x182d9e370
		Virtual Method Slot: 65535

	Method: ShowAiStateInfo_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2860
		Ram Offset 0x182da3a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowAggro:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D0B0
		Ram Offset 0x182d9e2b0
		Virtual Method Slot: 65535

	Method: ShowAggro_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA24B0
		Ram Offset 0x182da36b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowAlert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9D1A0
		Ram Offset 0x182d9e3a0
		Virtual Method Slot: 65535

	Method: ShowAlert_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA2970
		Ram Offset 0x182da3b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: TryGetServerShowAi:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02DA3BA0
		Ram Offset 0x182da4da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: showAi
			Type: ProjectM.ShowAi
			Default Value: 
	Method: LevelUp_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA1400
		Ram Offset 0x182da2600
		Virtual Method Slot: 65535

	Method: ResetLevel_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA1E10
		Ram Offset 0x182da3010
		Virtual Method Slot: 65535

	Method: UnlockVBloodPassives_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3FD0
		Ram Offset 0x182da51d0
		Virtual Method Slot: 65535

	Method: UnlockVBloodAbilities_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3F00
		Ram Offset 0x182da5100
		Virtual Method Slot: 65535

	Method: UnlockVBloodShapeshifts_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA40A0
		Ram Offset 0x182da52a0
		Virtual Method Slot: 65535

	Method: ClearTutorialProgression_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9AA30
		Ram Offset 0x182d9bc30
		Virtual Method Slot: 65535

	Method: CopyPositionDump_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9ABD0
		Ram Offset 0x182d9bdd0
		Virtual Method Slot: 65535

	Method: CopyDebugDump_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9AB00
		Ram Offset 0x182d9bd00
		Virtual Method Slot: 65535

	Method: CreateDebugDump_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9ACA0
		Ram Offset 0x182d9bea0
		Virtual Method Slot: 65535

	Method: CreatePerformanceDump_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9AD70
		Ram Offset 0x182d9bf70
		Virtual Method Slot: 65535

	Method: OpenCrashDumpFolder_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA1BA0
		Ram Offset 0x182da2da0
		Virtual Method Slot: 65535

	Method: OpenLogsFolder_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA1D40
		Ram Offset 0x182da2f40
		Virtual Method Slot: 65535

	Method: OpenEditorLogsFolder_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA1C70
		Ram Offset 0x182da2e70
		Virtual Method Slot: 65535

	Method: DummySpawnThing_OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9BCE0
		Ram Offset 0x182d9cee0
		Virtual Method Slot: 65535

	Method: DummyDoOther_OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9BBF0
		Ram Offset 0x182d9cdf0
		Virtual Method Slot: 65535

	Method: DummySliderTest_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9BC50
		Ram Offset 0x182d9ce50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: DebugGrid_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9AF50
		Ram Offset 0x182d9c150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetHudState_HUD:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CA10
		Ram Offset 0x182d9dc10
		Virtual Method Slot: 65535

	Method: GetHudState_CharacterHUDs:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C9B0
		Ram Offset 0x182d9dbb0
		Virtual Method Slot: 65535

	Method: GetHudState_Minimap:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CA90
		Ram Offset 0x182d9dc90
		Virtual Method Slot: 65535

	Method: GetHudState_EdgeIcons:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C9F0
		Ram Offset 0x182d9dbf0
		Virtual Method Slot: 65535

	Method: GetHudState_Achievements:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C990
		Ram Offset 0x182d9db90
		Virtual Method Slot: 65535

	Method: GetHudState_Clan:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9C9D0
		Ram Offset 0x182d9dbd0
		Virtual Method Slot: 65535

	Method: GetHudState_Replay:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CAB0
		Ram Offset 0x182d9dcb0
		Virtual Method Slot: 65535

	Method: GetHudState_SCT:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CAD0
		Ram Offset 0x182d9dcd0
		Virtual Method Slot: 65535

	Method: GetHudState_Logs:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CA50
		Ram Offset 0x182d9dc50
		Virtual Method Slot: 65535

	Method: GetHudState_HudMenus:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CA30
		Ram Offset 0x182d9dc30
		Virtual Method Slot: 65535

	Method: GetHudState_MenuLinks:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CA70
		Ram Offset 0x182d9dc70
		Virtual Method Slot: 65535

	Method: GetHudState_SpecialWakeupText:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CAF0
		Ram Offset 0x182d9dcf0
		Virtual Method Slot: 65535

	Method: GetHudState_VersionData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02D9CB10
		Ram Offset 0x182d9dd10
		Virtual Method Slot: 65535

	Method: DisableHudElement_HUD_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B490
		Ram Offset 0x182d9c690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_CharacterHUDs_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B400
		Ram Offset 0x182d9c600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_Minimap_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B550
		Ram Offset 0x182d9c750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_EdgeIcons_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B460
		Ram Offset 0x182d9c660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_Achievements_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B3D0
		Ram Offset 0x182d9c5d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_Clan_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B430
		Ram Offset 0x182d9c630
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_Replay_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B580
		Ram Offset 0x182d9c780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_SCT_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B5B0
		Ram Offset 0x182d9c7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_Logs_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B4F0
		Ram Offset 0x182d9c6f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_MenuLinks_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B520
		Ram Offset 0x182d9c720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_SpecialWakeupMenu_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B5E0
		Ram Offset 0x182d9c7e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_VersionData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B610
		Ram Offset 0x182d9c810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_HudMenus_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02D9B4C0
		Ram Offset 0x182d9c6c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3CA0
		Ram Offset 0x182da4ea0
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3CB0
		Ram Offset 0x182da4eb0
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3CC0
		Ram Offset 0x182da4ec0
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3CD0
		Ram Offset 0x182da4ed0
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3CE0
		Ram Offset 0x182da4ee0
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3CF0
		Ram Offset 0x182da4ef0
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3D00
		Ram Offset 0x182da4f00
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3D10
		Ram Offset 0x182da4f10
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3D20
		Ram Offset 0x182da4f20
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02DA3D30
		Ram Offset 0x182da4f30
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C796E0
		Ram Offset 0x180c7a8e0
		Virtual Method Slot: 4
