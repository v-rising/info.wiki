Type: BatFormFog:
	Base Class: 
		UnityEngine.Rendering.HighDefinition.CustomPostProcessVolumeComponent

	Interfaces:
		UnityEngine.Rendering.HighDefinition.IPostProcessComponent

	Static Field: kShaderName
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Hidden/Shader/BatFormFog

	Field: intensity
		Type: UnityEngine.Rendering.ClampedFloatParameter
		Offset in Defining Type: 0x40
		Has Default: False

	Field: fogColor
		Type: UnityEngine.Rendering.ColorParameter
		Offset in Defining Type: 0x48
		Has Default: False

	Field: fogRadius
		Type: UnityEngine.Rendering.ClampedFloatParameter
		Offset in Defining Type: 0x50
		Has Default: False

	Field: fogBlendStartDistance
		Type: UnityEngine.Rendering.ClampedFloatParameter
		Offset in Defining Type: 0x58
		Has Default: False

	Field: m_Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0x60
		Has Default: False

	Field: IntensityProperty
		Type: System.Int32
		Offset in Defining Type: 0x68
		Has Default: False

	Field: InputTextureProperty
		Type: System.Int32
		Offset in Defining Type: 0x6C
		Has Default: False

	Field: FogRadiusProperty
		Type: System.Int32
		Offset in Defining Type: 0x70
		Has Default: False

	Field: FogBlendStartProperty
		Type: System.Int32
		Offset in Defining Type: 0x74
		Has Default: False

	Field: BatFogColorProperty
		Type: System.Int32
		Offset in Defining Type: 0x78
		Has Default: False

	Field: LocalPlayerPosProperty
		Type: System.Int32
		Offset in Defining Type: 0x7C
		Has Default: False

	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0479BD10
		Ram Offset 0x18479c910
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
		File Offset 0x0479C0A0
		Ram Offset 0x18479cca0
		Virtual Method Slot: 10

	Method: Render:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479BDB0
		Ram Offset 0x18479c9b0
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
		File Offset 0x0479BCB0
		Ram Offset 0x18479c8b0
		Virtual Method Slot: 12

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0479C280
		Ram Offset 0x18479ce80
		Virtual Method Slot: 65535
