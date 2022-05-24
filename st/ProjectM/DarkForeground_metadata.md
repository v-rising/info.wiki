Type: DarkForeground:
	Base Class: 
		UnityEngine.Rendering.HighDefinition.CustomPostProcessVolumeComponent

	Interfaces:
		UnityEngine.Rendering.HighDefinition.IPostProcessComponent

	Nested Types:
		DarkForeground/BlendMode
		DarkForeground/BlendModeParameter

	Static Field: kShaderName
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Hidden/Shader/DarkForeground

	Field: intensity
		Type: UnityEngine.Rendering.ClampedFloatParameter
		Offset in Defining Type: 0x40
		Has Default: False

	Field: interpolatedDepth
		Type: UnityEngine.Rendering.ClampedFloatParameter
		Offset in Defining Type: 0x48
		Has Default: False

	Field: foregroundColor
		Type: UnityEngine.Rendering.ColorParameter
		Offset in Defining Type: 0x50
		Has Default: False

	Field: distance
		Type: UnityEngine.Rendering.ClampedFloatParameter
		Offset in Defining Type: 0x58
		Has Default: False

	Field: blendMode
		Type: DarkForeground/BlendModeParameter
		Offset in Defining Type: 0x60
		Has Default: False

	Field: m_Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0x68
		Has Default: False

	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B84D30
		Ram Offset 0x184b85930
		Virtual Method Slot: 13

	Method: get_injectionPoint:
		Accessibility: Public
		Return Type: UnityEngine.Rendering.HighDefinition.CustomPostProcessInjectionPoint
		File Offset 0x000CA7A0
		Ram Offset 0x1800cb3a0
		Virtual Method Slot: 8

	Method: Setup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B850B0
		Ram Offset 0x184b85cb0
		Virtual Method Slot: 10

	Method: Render:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B84E10
		Ram Offset 0x184b85a10
		Virtual Method Slot: 11

		Parameter 0:
			Name: cmd
			Type: UnityEngine.Rendering.CommandBuffer
			Default Value: 
		Parameter 1:
			Name: camera
			Type: UnityEngine.Rendering.HighDefinition.HDCamera
			Default Value: 
		Parameter 2:
			Name: source
			Type: UnityEngine.Rendering.RTHandle
			Default Value: 
		Parameter 3:
			Name: destination
			Type: UnityEngine.Rendering.RTHandle
			Default Value: 
	Method: Cleanup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B84CD0
		Ram Offset 0x184b858d0
		Virtual Method Slot: 12

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B851D0
		Ram Offset 0x184b85dd0
		Virtual Method Slot: 65535
