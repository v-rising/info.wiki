Type: ProjectM.UI.ReplayHUDSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.ReplayHUDSystem/Screenshot
		ProjectM.UI.ReplayHUDSystem/ReplayPlayerData
		ProjectM.UI.ReplayHUDSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0

	Static Field: START_RECORDING_TEXT
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: STOP_RECORDING_TEXT
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: PAUSE_TEXT
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: RESUME_TEXT
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _ReplayParent
		Type: ProjectM.UI.ReplayHUDParent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _PointerDown
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: START_SWEEP_RECORDING_TEXT
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ClientReplayPlayerEnabledAccessor
		Type: SingletonAccessor`1<ProjectM.Replays.ClientReplayPlayerEnabled>
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: STOP_SWEEP_RECORDING_TEXT
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: START_SWEEP_PLAYBACK_TEXT
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _PersistentReplayDataAccessor
		Type: SingletonAccessor`1<ProjectM.UI.PersistentReplayData>
		Offset in Defining Type: 0x38
		Has Default: False

	Static Field: STOP_SWEEP_PLAYBACK_TEXT
		Type: System.String
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _Sprites
		Type: System.Collections.Generic.List`1<UnityEngine.Sprite>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _Data
		Type: ProjectM.UI.ReplayHUDSystem/ReplayPlayerData
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _TimeScaleInitialized
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _PrePauseTimeScale
		Type: System.Single
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _SingletonEntityQuery_TimeScale_34
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x78
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0273DE70
		Ram Offset 0x18273f070
		Virtual Method Slot: 5

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0273E0C0
		Ram Offset 0x18273f2c0
		Virtual Method Slot: 7

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0273E010
		Ram Offset 0x18273f210
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0273E150
		Ram Offset 0x18273f350
		Virtual Method Slot: 13

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0273EA90
		Ram Offset 0x18273fc90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.UI.ReplayHUDSystem/ReplayPlayerData
			Default Value: 
	Method: SetActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0273EC70
		Ram Offset 0x18273fe70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: FindSprite:
		Accessibility: Private
		Return Type: UnityEngine.Sprite
		File Offset 0x0273D120
		Ram Offset 0x18273e320
		Virtual Method Slot: 65535

	Method: HandleSliderPointerUp:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0273D2D0
		Ram Offset 0x18273e4d0
		Virtual Method Slot: 65535

	Method: HandleSliderPointerDown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0273D280
		Ram Offset 0x18273e480
		Virtual Method Slot: 65535

	Method: HandleToggleRecordingClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0273D4D0
		Ram Offset 0x18273e6d0
		Virtual Method Slot: 65535

	Method: IsPaused:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0273D9D0
		Ram Offset 0x18273ebd0
		Virtual Method Slot: 65535

	Method: HandleTogglePauseClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0273D430
		Ram Offset 0x18273e630
		Virtual Method Slot: 65535

	Method: IsRecordingCameraSweep:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0273DB00
		Ram Offset 0x18273ed00
		Virtual Method Slot: 65535

	Method: IsPlayingCameraSweep:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0273DA30
		Ram Offset 0x18273ec30
		Virtual Method Slot: 65535

	Method: HandleToggleSweepRecordingClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0273D7B0
		Ram Offset 0x18273e9b0
		Virtual Method Slot: 65535

	Method: HandleToggleSweepPlaybackClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0273D630
		Ram Offset 0x18273e830
		Virtual Method Slot: 65535

	Method: IsHovered:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x0273D930
		Ram Offset 0x18273eb30
		Virtual Method Slot: 65535

	Method: GetPersistentTimeScale:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0273D240
		Ram Offset 0x18273e440
		Virtual Method Slot: 65535

	Method: SetPersistentTimeScale:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0273ECC0
		Ram Offset 0x18273fec0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0273F330
		Ram Offset 0x182740530
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0273F1A0
		Ram Offset 0x1827403a0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__21_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0273EDB0
		Ram Offset 0x18273ffb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: canvasBase
			Type: ProjectM.UI.UICanvasBase
			Default Value: 
	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0273DBD0
		Ram Offset 0x18273edd0
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0273F040
		Ram Offset 0x182740240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 