Type: ProjectM.InputSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.InputSystem/InputContextState

	Static Field: _GetInputMapProfilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: AnalogCount
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 10

	Static Field: _GetInputFlagFromAnalogInputMapMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x8
		Has Default: False

	Field: DefaultInputSettings
		Type: ProjectM.InputSettings
		Offset in Defining Type: 0x18
		Has Default: False

	Field: InputSettings
		Type: ProjectM.InputSettings
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MergedInputSettings
		Type: ProjectM.InputSettings
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _InputContexts
		Type: System.Collections.Generic.List`1<ProjectM.InputSystem/InputContextState>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _DenyModificationsOfInputContexts
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <ControllerType>k__BackingField
		Type: ProjectM.ControllerType
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: _AnalogValues
		Type: System.Single[]
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _ControlsVisualMapping
		Type: ControlsVisualMapping
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MouseWorldPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x50
		Has Default: False

	Field: MouseWorldPositionPerspectivePlane
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: MouseWorldPositionPlayerPlane
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x68
		Has Default: False

	Field: MouseWorldPositionPlayerPlaneTerrainProjection
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x74
		Has Default: False

	Field: InputChangeVersion
		Type: System.Int32
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CachedKeycodeToString
		Type: System.Collections.Generic.Dictionary`2<UnityEngine.KeyCode,System.String>
		Offset in Defining Type: 0x88
		Has Default: False

	Method: get_ControllerType:
		Accessibility: Public
		Return Type: ProjectM.ControllerType
		File Offset 0x00C94660
		Ram Offset 0x180c95860
		Virtual Method Slot: 65535

	Method: set_ControllerType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C94940
		Ram Offset 0x180c95b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.ControllerType
			Default Value: 
	Method: BumpVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CC280
		Ram Offset 0x1833cd480
		Virtual Method Slot: 65535

	Method: GetInputFlagFromAnalogInputMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CC290
		Ram Offset 0x1833cd490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: analogInputType
			Type: ProjectM.AnalogInput
			Default Value: 
		Parameter 1:
			Name: positive
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: inputText
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: inputIcon
			Type: UnityEngine.Sprite
			Default Value: 
		Parameter 4:
			Name: primary
			Type: System.Boolean
			Default Value: True
	Method: GetKeyCodeString:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x033CCB50
		Ram Offset 0x1833cdd50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCode
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: GetKeyInputMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CCC60
		Ram Offset 0x1833cde60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 1:
			Name: inputText
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: inputIcon
			Type: UnityEngine.Sprite
			Default Value: 
		Parameter 3:
			Name: primary
			Type: System.Boolean
			Default Value: True
	Method: AddInputContext:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0140E110
		Ram Offset 0x18140f310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputContext
			Type: TContext
			Default Value: 
		Parameter 1:
			Name: order
			Type: System.Int32
			Default Value: 0
	Method: AddInputContext:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CC010
		Ram Offset 0x1833cd210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputContext
			Type: ProjectM.IInputContext
			Default Value: 
		Parameter 1:
			Name: contextOwner
			Type: Unity.Entities.World
			Default Value: 
		Parameter 2:
			Name: order
			Type: System.Int32
			Default Value: 0
	Method: AddInputContext:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033CC020
		Ram Offset 0x1833cd220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputContext
			Type: ProjectM.IInputContext
			Default Value: 
		Parameter 1:
			Name: contextOwner
			Type: System.Object
			Default Value: 
		Parameter 2:
			Name: order
			Type: System.Int32
			Default Value: 
	Method: RemoveInputContext:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CEB90
		Ram Offset 0x1833cfd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputContext
			Type: ProjectM.IInputContext
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x033CDC90
		Ram Offset 0x1833cee90
		Virtual Method Slot: 5

	Method: RestoreToDefault:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CECD0
		Ram Offset 0x1833cfed0
		Virtual Method Slot: 65535

	Method: SaveSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033CED40
		Ram Offset 0x1833cff40
		Virtual Method Slot: 65535

	Method: ModifyKeyInputSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CD980
		Ram Offset 0x1833ceb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 1:
			Name: newKey
			Type: UnityEngine.KeyCode
			Default Value: 
		Parameter 2:
			Name: primary
			Type: System.Boolean
			Default Value: 
	Method: ModifyAnalogSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CD5B0
		Ram Offset 0x1833ce7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: analogInput
			Type: ProjectM.AnalogInput
			Default Value: 
		Parameter 1:
			Name: newKey
			Type: UnityEngine.KeyCode
			Default Value: 
		Parameter 2:
			Name: positive
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: primary
			Type: System.Boolean
			Default Value: 
	Method: SetupMergedSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CF2F0
		Ram Offset 0x1833d04f0
		Virtual Method Slot: 65535

	Method: SetupController:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033CEDD0
		Ram Offset 0x1833cffd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: controller
			Type: ProjectM.ControllerType
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x033CDCA0
		Ram Offset 0x1833ceea0
		Virtual Method Slot: 13

	Method: IsContextRegistered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033CD4E0
		Ram Offset 0x1833ce6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputContext
			Type: ProjectM.IInputContext
			Default Value: 
	Method: TryGetAnalogInputLocalization:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033CF790
		Ram Offset 0x1833d0990
		Virtual Method Slot: 65535

		Parameter 0:
			Name: analogInput
			Type: ProjectM.AnalogInput
			Default Value: 
		Parameter 1:
			Name: positive
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: loc
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: TryGetInputFlagLocalization:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033CF8D0
		Ram Offset 0x1833d0ad0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputFlag
			Type: ProjectM.InputFlag
			Default Value: 
		Parameter 1:
			Name: loc
			Type: StunLocalization.LocalizationKey
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033CFA90
		Ram Offset 0x1833d0c90
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033CF9F0
		Ram Offset 0x1833d0bf0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
