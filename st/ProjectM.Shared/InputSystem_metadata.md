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
		File Offset 0x018A9330
		Ram Offset 0x1818a9f30
		Virtual Method Slot: 65535

	Method: set_ControllerType:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A9340
		Ram Offset 0x1818a9f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: ProjectM.ControllerType
			Default Value: 
	Method: BumpVersion:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A5A20
		Ram Offset 0x1818a6620
		Virtual Method Slot: 65535

	Method: GetInputFlagFromAnalogInputMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A5A30
		Ram Offset 0x1818a6630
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
		File Offset 0x018A62F0
		Ram Offset 0x1818a6ef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: keyCode
			Type: UnityEngine.KeyCode
			Default Value: 
	Method: GetKeyInputMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A6400
		Ram Offset 0x1818a7000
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
		File Offset 0x0008AB10
		Ram Offset 0x18008b710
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
		File Offset 0x018A57B0
		Ram Offset 0x1818a63b0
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
		File Offset 0x018A57C0
		Ram Offset 0x1818a63c0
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
		File Offset 0x018A8330
		Ram Offset 0x1818a8f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputContext
			Type: ProjectM.IInputContext
			Default Value: 
	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x018A7430
		Ram Offset 0x1818a8030
		Virtual Method Slot: 5

	Method: RestoreToDefault:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A8470
		Ram Offset 0x1818a9070
		Virtual Method Slot: 65535

	Method: SaveSettings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A84E0
		Ram Offset 0x1818a90e0
		Virtual Method Slot: 65535

	Method: ModifyKeyInputSetting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A7120
		Ram Offset 0x1818a7d20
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
		File Offset 0x018A6D50
		Ram Offset 0x1818a7950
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
		File Offset 0x018A8A90
		Ram Offset 0x1818a9690
		Virtual Method Slot: 65535

	Method: SetupController:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A8570
		Ram Offset 0x1818a9170
		Virtual Method Slot: 65535

		Parameter 0:
			Name: controller
			Type: ProjectM.ControllerType
			Default Value: 
	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x018A7440
		Ram Offset 0x1818a8040
		Virtual Method Slot: 13

	Method: IsContextRegistered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018A6C80
		Ram Offset 0x1818a7880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputContext
			Type: ProjectM.IInputContext
			Default Value: 
	Method: TryGetAnalogInputLocalization:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018A8F30
		Ram Offset 0x1818a9b30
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
		File Offset 0x018A9070
		Ram Offset 0x1818a9c70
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
		File Offset 0x018A9230
		Ram Offset 0x1818a9e30
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A9190
		Ram Offset 0x1818a9d90
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0043ACE0
		Ram Offset 0x18043b8e0
		Virtual Method Slot: 4
