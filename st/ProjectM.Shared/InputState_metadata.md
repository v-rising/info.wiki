Type: ProjectM.InputState:
	Base Class: 
		System.ValueType

	Interfaces:

	Nested Types:
		ProjectM.InputState/<AnalogValues>e__FixedBuffer

	Field: ControllerType
		Type: ProjectM.ControllerType
		Offset in Defining Type: 0x0
		Has Default: False

	Field: InputsUp
		Type: ProjectM.InputFlag
		Offset in Defining Type: 0x8
		Has Default: False

	Field: InputsDown
		Type: ProjectM.InputFlag
		Offset in Defining Type: 0x10
		Has Default: False

	Field: InputsPressed
		Type: ProjectM.InputFlag
		Offset in Defining Type: 0x18
		Has Default: False

	Field: InputsUpInThisContext
		Type: ProjectM.InputFlag
		Offset in Defining Type: 0x20
		Has Default: False

	Field: InputsDownInThisContext
		Type: ProjectM.InputFlag
		Offset in Defining Type: 0x28
		Has Default: False

	Field: InputsPressedInThisContext
		Type: ProjectM.InputFlag
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MouseWorldPosition
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MouseWorldPerspectivePositionPlane
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x44
		Has Default: False

	Field: MouseWorldPositionPlayerPlane
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x50
		Has Default: False

	Field: MouseWorldPositionPlayerPlaneTerrainProjection
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: AnalogValues
		Type: ProjectM.InputState/<AnalogValues>e__FixedBuffer
		Offset in Defining Type: 0x68
		Has Default: False

	Method: IsInputUp:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018A5740
		Ram Offset 0x1818a6340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.InputFlag
			Default Value: 
	Method: IsInputDown:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018A5710
		Ram Offset 0x1818a6310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.InputFlag
			Default Value: 
	Method: IsInputPressed:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018A5720
		Ram Offset 0x1818a6320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.InputFlag
			Default Value: 
	Method: IsInputUpInThisContext:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018A5730
		Ram Offset 0x1818a6330
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.InputFlag
			Default Value: 
	Method: IsInputsPressedInThisContext:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018A5760
		Ram Offset 0x1818a6360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.InputFlag
			Default Value: 
	Method: IsInputsDownInThisContext:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x018A5750
		Ram Offset 0x1818a6350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: flag
			Type: ProjectM.InputFlag
			Default Value: 
	Method: GetAnalogValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x018A56E0
		Ram Offset 0x1818a62e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputType
			Type: ProjectM.AnalogInput
			Default Value: 
	Method: SetAnalogValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x018A5770
		Ram Offset 0x1818a6370
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inputType
			Type: ProjectM.AnalogInput
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Single
			Default Value: 