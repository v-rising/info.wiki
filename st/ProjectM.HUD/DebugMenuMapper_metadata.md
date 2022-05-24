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
		File Offset 0x00830E20
		Ram Offset 0x180831a20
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
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0142D520
		Ram Offset 0x18142e120
		Virtual Method Slot: 5

	Method: OnStartRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0142D630
		Ram Offset 0x18142e230
		Virtual Method Slot: 6

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00825BF0
		Ram Offset 0x1808267f0
		Virtual Method Slot: 7

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0142D9B0
		Ram Offset 0x18142e5b0
		Virtual Method Slot: 13

	Method: DrawCurrentTab:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014277A0
		Ram Offset 0x1814283a0
		Virtual Method Slot: 65535

	Method: StartTab:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142F530
		Ram Offset 0x181430130
		Virtual Method Slot: 65535

	Method: EndTab:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427F00
		Ram Offset 0x181428b00
		Virtual Method Slot: 65535

	Method: InitMenuItems:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014299A0
		Ram Offset 0x18142a5a0
		Virtual Method Slot: 65535

	Method: InitTabButtons:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014299C0
		Ram Offset 0x18142a5c0
		Virtual Method Slot: 65535

	Method: InitializeTabButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142D0C0
		Ram Offset 0x18142dcc0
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
		File Offset 0x0142DE60
		Ram Offset 0x18142ea60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tabValue
			Type: ProjectM.UI.DebugTab
			Default Value: 
	Method: InitTab_General:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142ACF0
		Ram Offset 0x18142b8f0
		Virtual Method Slot: 65535

	Method: InitTab_Graphics:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142B650
		Ram Offset 0x18142c250
		Virtual Method Slot: 65535

	Method: InitTab_GraphicsII:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142B5D0
		Ram Offset 0x18142c1d0
		Virtual Method Slot: 65535

	Method: InitTab_Audio:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142A320
		Ram Offset 0x18142af20
		Virtual Method Slot: 65535

	Method: InitTab_AI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01429D70
		Ram Offset 0x18142a970
		Virtual Method Slot: 65535

	Method: InitTab_HUD:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142BC00
		Ram Offset 0x18142c800
		Virtual Method Slot: 65535

	Method: InitTab_Progression:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142CCF0
		Ram Offset 0x18142d8f0
		Virtual Method Slot: 65535

	Method: InitTab_BugReporting:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142A3E0
		Ram Offset 0x18142afe0
		Virtual Method Slot: 65535

	Method: InitTab_Build:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142A6E0
		Ram Offset 0x18142b2e0
		Virtual Method Slot: 65535

	Method: InitTab_Other:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142C590
		Ram Offset 0x18142d190
		Virtual Method Slot: 65535

	Method: AddSpacing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01425F80
		Ram Offset 0x181426b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: height
			Type: System.Single
			Default Value: 
	Method: AddHeader:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01425BB0
		Ram Offset 0x1814267b0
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
		File Offset 0x01425CE0
		Ram Offset 0x1814268e0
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
		File Offset 0x014257D0
		Ram Offset 0x1814263d0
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
		File Offset 0x01425650
		Ram Offset 0x181426250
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
		File Offset 0x01425D90
		Ram Offset 0x181426990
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
		File Offset 0x01425B00
		Ram Offset 0x181426700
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
		File Offset 0x01425920
		Ram Offset 0x181426520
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
		File Offset 0x01428380
		Ram Offset 0x181428f80
		Virtual Method Slot: 65535

	Method: GetLocalPlayerTeamIdString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x01428A10
		Ram Offset 0x181429610
		Virtual Method Slot: 65535

	Method: GetLocalPlayerTeamId:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x01428BD0
		Ram Offset 0x1814297d0
		Virtual Method Slot: 65535

	Method: TryGetLocalUser:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0142F880
		Ram Offset 0x181430480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: GetTabElement:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01429700
		Ram Offset 0x18142a300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: ProjectM.UI.DebugMenuItem
			Default Value: 
	Method: TeamId_OnInputSubmitted:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142F740
		Ram Offset 0x181430340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
	Method: ShowCollision_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142E960
		Ram Offset 0x18142f560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowPlacement_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142F130
		Ram Offset 0x18142fd30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowLineOfSight_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142EE30
		Ram Offset 0x18142fa30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowCollisionState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014290B0
		Ram Offset 0x181429cb0
		Virtual Method Slot: 65535

	Method: GetShowPlacementState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014293D0
		Ram Offset 0x181429fd0
		Virtual Method Slot: 65535

	Method: TakeControl_OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142F670
		Ram Offset 0x181430270
		Virtual Method Slot: 65535

	Method: ShowPhysicsColliders_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142EFC0
		Ram Offset 0x18142fbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetPhysicsCollidersState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428DC0
		Ram Offset 0x1814299c0
		Virtual Method Slot: 65535

	Method: HighCastleRoofsEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014297B0
		Ram Offset 0x18142a3b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: LinnCastleRoofsEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142D340
		Ram Offset 0x18142df40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowFluffData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142EB60
		Ram Offset 0x18142f760
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowFluffDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014291B0
		Ram Offset 0x181429db0
		Virtual Method Slot: 65535

	Method: EnableBuildGridData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427CA0
		Ram Offset 0x1814288a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowTerrainHeightDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01429520
		Ram Offset 0x18142a120
		Virtual Method Slot: 65535

	Method: ShowGameplayHeightData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142ED40
		Ram Offset 0x18142f940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowGameplayHeightDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01429300
		Ram Offset 0x181429f00
		Virtual Method Slot: 65535

	Method: ShowTerrainBaseHeightData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142F240
		Ram Offset 0x18142fe40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowTerrainBaseHeightDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01429450
		Ram Offset 0x18142a050
		Virtual Method Slot: 65535

	Method: ShowGameplayBaseHeightData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142EC50
		Ram Offset 0x18142f850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowGameplayBaseHeightDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01429230
		Ram Offset 0x181429e30
		Virtual Method Slot: 65535

	Method: ShowControllableAreas_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142EA70
		Ram Offset 0x18142f670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowControllableAreasState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01429130
		Ram Offset 0x181429d30
		Virtual Method Slot: 65535

	Method: GetLineOfSightState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014289A0
		Ram Offset 0x1814295a0
		Virtual Method Slot: 65535

	Method: SetLineOfSight_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142E160
		Ram Offset 0x18142ed60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetEnableFluffState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014286B0
		Ram Offset 0x1814292b0
		Virtual Method Slot: 65535

	Method: EnableFluff_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427D90
		Ram Offset 0x181428990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: UnloadClientChunks_OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FBB0
		Ram Offset 0x1814307b0
		Virtual Method Slot: 65535

	Method: GetFadeOutEnabledState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428720
		Ram Offset 0x181429320
		Virtual Method Slot: 65535

	Method: FadeOutEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427F50
		Ram Offset 0x181428b50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: HitEffectsEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014298A0
		Ram Offset 0x18142a4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetForceRainEnabledState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428760
		Ram Offset 0x181429360
		Virtual Method Slot: 65535

	Method: ForceRainEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014280C0
		Ram Offset 0x181428cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetAimPreviewsEnabledState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014281B0
		Ram Offset 0x181428db0
		Virtual Method Slot: 65535

	Method: AimPreviewsEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426030
		Ram Offset 0x181426c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetMaterialChangesEnabledState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428D70
		Ram Offset 0x181429970
		Virtual Method Slot: 65535

	Method: MaterialChangesEnabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142D430
		Ram Offset 0x18142e030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: AllProgressionUnlocked_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426120
		Ram Offset 0x181426d20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: RevealMap_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142DD50
		Ram Offset 0x18142e950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: ShowTerrainHeightData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142F330
		Ram Offset 0x18142ff30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: Invulnerable_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142D180
		Ram Offset 0x18142dd80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DebugView_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426E40
		Ram Offset 0x181427a40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: BuildCosts_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426210
		Ram Offset 0x181426e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DisableTutorial_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014275C0
		Ram Offset 0x1814281c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DisableCooldowns_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427040
		Ram Offset 0x181427c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: SunDamageDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142F580
		Ram Offset 0x181430180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DurabilityDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427BB0
		Ram Offset 0x1814287b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DrainBloodDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014276B0
		Ram Offset 0x1814282b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: BuildingAreaRestrictionDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426300
		Ram Offset 0x181426f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: BuildingPlacementRestrictionsDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014265D0
		Ram Offset 0x1814271d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: BuildingFloorTerritoryDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014264E0
		Ram Offset 0x1814270e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: CastleHeartBloodEssenceDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014267B0
		Ram Offset 0x1814273b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: CastleBuildingLimitsDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014266C0
		Ram Offset 0x1814272c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: BuildingEnableDebugging_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014263F0
		Ram Offset 0x181426ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DropsDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427970
		Ram Offset 0x181428570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: UnlockAllWaypoints_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FC80
		Ram Offset 0x181430880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetDebugViewEnabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428530
		Ram Offset 0x181429130
		Virtual Method Slot: 65535

	Method: GetShowBuildGridDataState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01429050
		Ram Offset 0x181429c50
		Virtual Method Slot: 65535

	Method: GetBuildCostsDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428240
		Ram Offset 0x181428e40
		Virtual Method Slot: 65535

	Method: GetTutorialPopupDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01429760
		Ram Offset 0x18142a360
		Virtual Method Slot: 65535

	Method: GetAllProgressionUnlocked:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428200
		Ram Offset 0x181428e00
		Virtual Method Slot: 65535

	Method: GetRevealedMap:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428EE0
		Ram Offset 0x181429ae0
		Virtual Method Slot: 65535

	Method: GetDisableCooldowns:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014285C0
		Ram Offset 0x1814291c0
		Virtual Method Slot: 65535

	Method: GetPlayersInvulnerabilityEnabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428EC0
		Ram Offset 0x181429ac0
		Virtual Method Slot: 65535

	Method: GetSunDamageDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014296E0
		Ram Offset 0x18142a2e0
		Virtual Method Slot: 65535

	Method: GetDurabilityDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428690
		Ram Offset 0x181429290
		Virtual Method Slot: 65535

	Method: GetDrainBloodDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428640
		Ram Offset 0x181429240
		Virtual Method Slot: 65535

	Method: GetBuildingAreaRestrictionDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428260
		Ram Offset 0x181428e60
		Virtual Method Slot: 65535

	Method: GetPlacementRestrictionsDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428E90
		Ram Offset 0x181429a90
		Virtual Method Slot: 65535

	Method: GetBuildingFloorTerritoryDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014282C0
		Ram Offset 0x181428ec0
		Virtual Method Slot: 65535

	Method: GetCastleHeartBloodEssenceDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428320
		Ram Offset 0x181428f20
		Virtual Method Slot: 65535

	Method: GetCastleBuildingLimitsDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014282F0
		Ram Offset 0x181428ef0
		Virtual Method Slot: 65535

	Method: GetBuildingEnableDebugging:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428290
		Ram Offset 0x181428e90
		Virtual Method Slot: 65535

	Method: GetDropsDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428660
		Ram Offset 0x181429260
		Virtual Method Slot: 65535

	Method: GetAllWaypointsUnlocked:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428220
		Ram Offset 0x181428e20
		Virtual Method Slot: 65535

	Method: GetHitEffectsEnabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014287D0
		Ram Offset 0x1814293d0
		Virtual Method Slot: 65535

	Method: GetHighCastleRoofsEnabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014287A0
		Ram Offset 0x1814293a0
		Virtual Method Slot: 65535

	Method: GetLinnCastleRoofsEnabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014289E0
		Ram Offset 0x1814295e0
		Virtual Method Slot: 65535

	Method: SetDayButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142E090
		Ram Offset 0x18142ec90
		Virtual Method Slot: 65535

	Method: SetNightButton:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142E250
		Ram Offset 0x18142ee50
		Virtual Method Slot: 65535

	Method: GetDayNightCycleDisabled:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428350
		Ram Offset 0x181428f50
		Virtual Method Slot: 65535

	Method: DayNightCycleDisabled_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426CB0
		Ram Offset 0x1814278b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetUseDeathSequencesInsteadOfRagdolls:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01429780
		Ram Offset 0x18142a380
		Virtual Method Slot: 65535

	Method: GetDisableDynamicClouds:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014285E0
		Ram Offset 0x1814291e0
		Virtual Method Slot: 65535

	Method: UseDeathSequencesInsteadOfRagdolls_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FFE0
		Ram Offset 0x181430be0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: DisableDynamicClouds_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427130
		Ram Offset 0x181427d30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetDisableNpcsState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428610
		Ram Offset 0x181429210
		Virtual Method Slot: 65535

	Method: DisableNpcs_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014274B0
		Ram Offset 0x1814280b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetDisableAggroState:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428590
		Ram Offset 0x181429190
		Virtual Method Slot: 65535

	Method: DisableAggro_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426F30
		Ram Offset 0x181427b30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowAiPaths:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428FA0
		Ram Offset 0x181429ba0
		Virtual Method Slot: 65535

	Method: ShowAiPaths_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142E5B0
		Ram Offset 0x18142f1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowWorldPaths:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014295F0
		Ram Offset 0x18142a1f0
		Virtual Method Slot: 65535

	Method: ShowWorldPaths_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142F420
		Ram Offset 0x181430020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowAiDistances:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428F60
		Ram Offset 0x181429b60
		Virtual Method Slot: 65535

	Method: ShowAiDistances_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142E4A0
		Ram Offset 0x18142f0a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowAiStateInfo:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428FE0
		Ram Offset 0x181429be0
		Virtual Method Slot: 65535

	Method: ShowAiStateInfo_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142E6D0
		Ram Offset 0x18142f2d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowAggro:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428F20
		Ram Offset 0x181429b20
		Virtual Method Slot: 65535

	Method: ShowAggro_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142E320
		Ram Offset 0x18142ef20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetShowAlert:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01429010
		Ram Offset 0x181429c10
		Virtual Method Slot: 65535

	Method: ShowAlert_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142E7E0
		Ram Offset 0x18142f3e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: TryGetServerShowAi:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0142FA10
		Ram Offset 0x181430610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: showAi
			Type: ProjectM.ShowAi
			Default Value: 
	Method: LevelUp_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142D270
		Ram Offset 0x18142de70
		Virtual Method Slot: 65535

	Method: ResetLevel_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142DC80
		Ram Offset 0x18142e880
		Virtual Method Slot: 65535

	Method: UnlockVBloodPassives_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FE40
		Ram Offset 0x181430a40
		Virtual Method Slot: 65535

	Method: UnlockVBloodAbilities_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FD70
		Ram Offset 0x181430970
		Virtual Method Slot: 65535

	Method: UnlockVBloodShapeshifts_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FF10
		Ram Offset 0x181430b10
		Virtual Method Slot: 65535

	Method: ClearTutorialProgression_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014268A0
		Ram Offset 0x1814274a0
		Virtual Method Slot: 65535

	Method: CopyPositionDump_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426A40
		Ram Offset 0x181427640
		Virtual Method Slot: 65535

	Method: CopyDebugDump_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426970
		Ram Offset 0x181427570
		Virtual Method Slot: 65535

	Method: CreateDebugDump_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426B10
		Ram Offset 0x181427710
		Virtual Method Slot: 65535

	Method: CreatePerformanceDump_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426BE0
		Ram Offset 0x1814277e0
		Virtual Method Slot: 65535

	Method: OpenCrashDumpFolder_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142DA10
		Ram Offset 0x18142e610
		Virtual Method Slot: 65535

	Method: OpenLogsFolder_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142DBB0
		Ram Offset 0x18142e7b0
		Virtual Method Slot: 65535

	Method: OpenEditorLogsFolder_OnClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142DAE0
		Ram Offset 0x18142e6e0
		Virtual Method Slot: 65535

	Method: DummySpawnThing_OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427B50
		Ram Offset 0x181428750
		Virtual Method Slot: 65535

	Method: DummyDoOther_OnButtonClick:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427A60
		Ram Offset 0x181428660
		Virtual Method Slot: 65535

	Method: DummySliderTest_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427AC0
		Ram Offset 0x1814286c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: DebugGrid_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01426DC0
		Ram Offset 0x1814279c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: state
			Type: System.Boolean
			Default Value: 
	Method: GetHudState_HUD:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428880
		Ram Offset 0x181429480
		Virtual Method Slot: 65535

	Method: GetHudState_CharacterHUDs:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428820
		Ram Offset 0x181429420
		Virtual Method Slot: 65535

	Method: GetHudState_Minimap:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428900
		Ram Offset 0x181429500
		Virtual Method Slot: 65535

	Method: GetHudState_EdgeIcons:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428860
		Ram Offset 0x181429460
		Virtual Method Slot: 65535

	Method: GetHudState_Achievements:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428800
		Ram Offset 0x181429400
		Virtual Method Slot: 65535

	Method: GetHudState_Clan:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428840
		Ram Offset 0x181429440
		Virtual Method Slot: 65535

	Method: GetHudState_Replay:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428920
		Ram Offset 0x181429520
		Virtual Method Slot: 65535

	Method: GetHudState_SCT:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428940
		Ram Offset 0x181429540
		Virtual Method Slot: 65535

	Method: GetHudState_Logs:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014288C0
		Ram Offset 0x1814294c0
		Virtual Method Slot: 65535

	Method: GetHudState_HudMenus:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014288A0
		Ram Offset 0x1814294a0
		Virtual Method Slot: 65535

	Method: GetHudState_MenuLinks:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x014288E0
		Ram Offset 0x1814294e0
		Virtual Method Slot: 65535

	Method: GetHudState_SpecialWakeupText:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428960
		Ram Offset 0x181429560
		Virtual Method Slot: 65535

	Method: GetHudState_VersionData:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01428980
		Ram Offset 0x181429580
		Virtual Method Slot: 65535

	Method: DisableHudElement_HUD_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427300
		Ram Offset 0x181427f00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_CharacterHUDs_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427270
		Ram Offset 0x181427e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_Minimap_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014273C0
		Ram Offset 0x181427fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_EdgeIcons_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014272D0
		Ram Offset 0x181427ed0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_Achievements_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427240
		Ram Offset 0x181427e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_Clan_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014272A0
		Ram Offset 0x181427ea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_Replay_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x014273F0
		Ram Offset 0x181427ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_SCT_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427420
		Ram Offset 0x181428020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_Logs_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427360
		Ram Offset 0x181427f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_MenuLinks_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427390
		Ram Offset 0x181427f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_SpecialWakeupMenu_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427450
		Ram Offset 0x181428050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_VersionData_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427480
		Ram Offset 0x181428080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: DisableHudElement_HudMenus_OnValueChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01427330
		Ram Offset 0x181427f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: show
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FB10
		Ram Offset 0x181430710
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FB20
		Ram Offset 0x181430720
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FB30
		Ram Offset 0x181430730
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FB40
		Ram Offset 0x181430740
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FB50
		Ram Offset 0x181430750
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FB60
		Ram Offset 0x181430760
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FB70
		Ram Offset 0x181430770
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_7:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FB80
		Ram Offset 0x181430780
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_8:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FB90
		Ram Offset 0x181430790
		Virtual Method Slot: 65535

	Method: <InitTabButtons>b__20_9:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0142FBA0
		Ram Offset 0x1814307a0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x000C8910
		Ram Offset 0x1800c9510
		Virtual Method Slot: 4
