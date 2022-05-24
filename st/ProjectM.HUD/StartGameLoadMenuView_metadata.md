Type: ProjectM.UI.StartGameLoadMenuView:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.StartGameLoadMenuView/State
		ProjectM.UI.StartGameLoadMenuView/<>c

	Field: CinematicStartDelay
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PreLoadTime
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: LoadTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LogoNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LoadProgress
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BetaTermsNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x38
		Has Default: False

	Field: NdaNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ErrorNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ErrorMessageText
		Type: LocalizedText
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ExitButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x58
		Has Default: False

	Field: AnalyticsAgreementToggleGroup
		Type: UnityEngine.UI.ToggleGroup
		Offset in Defining Type: 0x60
		Has Default: False

	Field: AnalyticsAgreementToggle_Accept
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0x68
		Has Default: False

	Field: ExitButtonAnalytics
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x70
		Has Default: False

	Field: AcceptButtonAnalytics
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _BetaInfoTextClickHandler
		Type: ProjectM.UI.TMP_LinkClickHandler
		Offset in Defining Type: 0x80
		Has Default: False

	Field: NdaScrollbar
		Type: UnityEngine.UI.Scrollbar
		Offset in Defining Type: 0x88
		Has Default: False

	Field: NdaAgreementToggle_PrivacyPolicy
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0x90
		Has Default: False

	Field: NdaAgreementToggle_Tos
		Type: UnityEngine.UI.Toggle
		Offset in Defining Type: 0x98
		Has Default: False

	Field: NdaTosButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: NdaPrivacyPolicyButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: AcceptButtonNDA
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: ExitButtonNDA
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: LK_SteamNotRunning
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: LK_SteamInitFailed
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: LK_SteamworksDllNotFound
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: LK_GameNotOwned
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: LK_UnknownError
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x100
		Has Default: False

	Field: LK_AppMissmatch
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x110
		Has Default: False

	Field: LoadingHolder
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x120
		Has Default: False

	Field: HoldToSkipImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x128
		Has Default: False

	Field: HoldToSkipText
		Type: LocalizedText
		Offset in Defining Type: 0x130
		Has Default: False

	Field: VideoPlayer
		Type: ProjectM.UI.StunVideoPlayer
		Offset in Defining Type: 0x138
		Has Default: False

	Field: LongClip
		Type: ProjectM.UI.StunVideoAsset
		Offset in Defining Type: 0x140
		Has Default: False

	Field: ShortClip
		Type: ProjectM.UI.StunVideoAsset
		Offset in Defining Type: 0x148
		Has Default: False

	Field: _CinematicLoaded
		Type: System.Boolean
		Offset in Defining Type: 0x150
		Has Default: False

	Field: SoundMapper
		Type: ProjectM.UISoundMapping
		Offset in Defining Type: 0x158
		Has Default: False

	Field: _State
		Type: ProjectM.UI.StartGameLoadMenuView/State
		Offset in Defining Type: 0x160
		Has Default: False

	Field: _CinematicStartTime
		Type: System.Single
		Offset in Defining Type: 0x164
		Has Default: False

	Field: _PreLoadTime
		Type: System.Single
		Offset in Defining Type: 0x168
		Has Default: False

	Field: _LoadTime
		Type: System.Single
		Offset in Defining Type: 0x16C
		Has Default: False

	Field: _SteamPlatformSystem
		Type: ProjectM.Auth.SteamPlatformSystem
		Offset in Defining Type: 0x170
		Has Default: False

	Field: _StudioManagerSystem
		Type: ProjectM.Audio.StudioManagerSystem
		Offset in Defining Type: 0x178
		Has Default: False

	Field: _SteamInitializeState
		Type: ProjectM.Auth.PlatformInitState
		Offset in Defining Type: 0x180
		Has Default: False

	Field: _NdaScrollMaxValue
		Type: System.Single
		Offset in Defining Type: 0x184
		Has Default: False

	Field: <WaitingForPlatformInit>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x188
		Has Default: False

	Field: <PlatformInitState>k__BackingField
		Type: ProjectM.Auth.PlatformInitState
		Offset in Defining Type: 0x18C
		Has Default: False

	Method: get_WaitingForPlatformInit:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C45920
		Ram Offset 0x180c46520
		Virtual Method Slot: 65535

	Method: set_WaitingForPlatformInit:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00C45940
		Ram Offset 0x180c46540
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: get_PlatformInitState:
		Accessibility: Public
		Return Type: ProjectM.Auth.PlatformInitState
		File Offset 0x00C45910
		Ram Offset 0x180c46510
		Virtual Method Slot: 65535

	Method: set_PlatformInitState:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00C45930
		Ram Offset 0x180c46530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.Auth.PlatformInitState
			Default Value: 
	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C442B0
		Ram Offset 0x180c44eb0
		Virtual Method Slot: 65535

	Method: VideoPlayer_errorReceived:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C458A0
		Ram Offset 0x180c464a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: UnityEngine.Video.VideoPlayer
			Default Value: 
		Parameter 1:
			Name: message
			Type: System.String
			Default Value: 
	Method: VideoPlayer_started:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C458D0
		Ram Offset 0x180c464d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: UnityEngine.Video.VideoPlayer
			Default Value: 
	Method: ExitGame:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00824A20
		Ram Offset 0x180825620
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C448C0
		Ram Offset 0x180c454c0
		Virtual Method Slot: 65535

	Method: SetMuteMusic:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C44890
		Ram Offset 0x180c45490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mute
			Type: System.Boolean
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C44BE0
		Ram Offset 0x180c457e0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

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
		File Offset 0x00C458E0
		Ram Offset 0x180c464e0
		Virtual Method Slot: 65535

	Method: <Awake>b__53_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C44AE0
		Ram Offset 0x180c456e0
		Virtual Method Slot: 65535

	Method: <Awake>b__53_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C44BD0
		Ram Offset 0x180c457d0
		Virtual Method Slot: 65535
