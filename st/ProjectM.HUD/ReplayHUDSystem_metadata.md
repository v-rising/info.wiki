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
		File Offset 0x00F170B0
		Ram Offset 0x180f17cb0
		Virtual Method Slot: 5

	Method: OnStopRunning:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F17300
		Ram Offset 0x180f17f00
		Virtual Method Slot: 7

	Method: OnDestroy:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F17250
		Ram Offset 0x180f17e50
		Virtual Method Slot: 9

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00F17390
		Ram Offset 0x180f17f90
		Virtual Method Slot: 13

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F17CD0
		Ram Offset 0x180f188d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ProjectM.UI.ReplayHUDSystem/ReplayPlayerData
			Default Value: 
	Method: SetActive:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F17EB0
		Ram Offset 0x180f18ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: FindSprite:
		Accessibility: Private
		Return Type: UnityEngine.Sprite
		File Offset 0x00F16360
		Ram Offset 0x180f16f60
		Virtual Method Slot: 65535

	Method: HandleSliderPointerUp:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F16510
		Ram Offset 0x180f17110
		Virtual Method Slot: 65535

	Method: HandleSliderPointerDown:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F164C0
		Ram Offset 0x180f170c0
		Virtual Method Slot: 65535

	Method: HandleToggleRecordingClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F16710
		Ram Offset 0x180f17310
		Virtual Method Slot: 65535

	Method: IsPaused:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F16C10
		Ram Offset 0x180f17810
		Virtual Method Slot: 65535

	Method: HandleTogglePauseClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F16670
		Ram Offset 0x180f17270
		Virtual Method Slot: 65535

	Method: IsRecordingCameraSweep:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F16D40
		Ram Offset 0x180f17940
		Virtual Method Slot: 65535

	Method: IsPlayingCameraSweep:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F16C70
		Ram Offset 0x180f17870
		Virtual Method Slot: 65535

	Method: HandleToggleSweepRecordingClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F169F0
		Ram Offset 0x180f175f0
		Virtual Method Slot: 65535

	Method: HandleToggleSweepPlaybackClicked:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F16870
		Ram Offset 0x180f17470
		Virtual Method Slot: 65535

	Method: IsHovered:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00F16B70
		Ram Offset 0x180f17770
		Virtual Method Slot: 65535

	Method: GetPersistentTimeScale:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x00F16480
		Ram Offset 0x180f17080
		Virtual Method Slot: 65535

	Method: SetPersistentTimeScale:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F17F00
		Ram Offset 0x180f18b00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00F18570
		Ram Offset 0x180f19170
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F183E0
		Ram Offset 0x180f18fe0
		Virtual Method Slot: 65535

	Method: <OnUpdate>b__21_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00F17FF0
		Ram Offset 0x180f18bf0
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
		File Offset 0x00F16E10
		Ram Offset 0x180f17a10
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForOnUpdate_LambdaJob0_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00F18280
		Ram Offset 0x180f18e80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 