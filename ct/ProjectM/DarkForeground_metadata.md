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
		File Offset 0x02AE4570
		Ram Offset 0x182ae5770
		Virtual Method Slot: 13

	Method: get_injectionPoint:
		Accessibility: Public
		Return Type: UnityEngine.Rendering.HighDefinition.CustomPostProcessInjectionPoint
		File Offset 0x00CA7920
		Ram Offset 0x180ca8b20
		Virtual Method Slot: 8

	Method: Setup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE48F0
		Ram Offset 0x182ae5af0
		Virtual Method Slot: 10

	Method: Render:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE4650
		Ram Offset 0x182ae5850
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
		File Offset 0x02AE4510
		Ram Offset 0x182ae5710
		Virtual Method Slot: 12

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE4A10
		Ram Offset 0x182ae5c10
		Virtual Method Slot: 65535
