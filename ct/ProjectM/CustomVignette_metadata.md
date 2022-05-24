Type: CustomVignette:
	Base Class: 
		UnityEngine.Rendering.HighDefinition.CustomPostProcessVolumeComponent

	Interfaces:
		UnityEngine.Rendering.HighDefinition.IPostProcessComponent

	Static Field: kShaderName
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Hidden/Shader/CustomVignette

	Field: Intensity
		Type: UnityEngine.Rendering.FloatParameter
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ColorTint
		Type: UnityEngine.Rendering.ColorParameter
		Offset in Defining Type: 0x48
		Has Default: False

	Field: UvPolarCoordinates
		Type: UnityEngine.Rendering.BoolParameter
		Offset in Defining Type: 0x50
		Has Default: False

	Field: OverlayTexture
		Type: UnityEngine.Rendering.TextureParameter
		Offset in Defining Type: 0x58
		Has Default: False

	Field: OverlayTilingScrolling
		Type: UnityEngine.Rendering.Vector4Parameter
		Offset in Defining Type: 0x60
		Has Default: False

	Field: SecOverlayTex
		Type: UnityEngine.Rendering.TextureParameter
		Offset in Defining Type: 0x68
		Has Default: False

	Field: SecOverlayTilingScrolling
		Type: UnityEngine.Rendering.Vector4Parameter
		Offset in Defining Type: 0x70
		Has Default: False

	Field: MaskTexture
		Type: UnityEngine.Rendering.TextureParameter
		Offset in Defining Type: 0x78
		Has Default: False

	Field: DistortionTexture
		Type: UnityEngine.Rendering.TextureParameter
		Offset in Defining Type: 0x80
		Has Default: False

	Field: DistortionTilingScrolling
		Type: UnityEngine.Rendering.Vector4Parameter
		Offset in Defining Type: 0x88
		Has Default: False

	Field: Distortion
		Type: UnityEngine.Rendering.ClampedFloatParameter
		Offset in Defining Type: 0x90
		Has Default: False

	Field: m_Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0x98
		Has Default: False

	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02AE2220
		Ram Offset 0x182ae3420
		Virtual Method Slot: 13

	Method: get_injectionPoint:
		Accessibility: Public
		Return Type: UnityEngine.Rendering.HighDefinition.CustomPostProcessInjectionPoint
		File Offset 0x00CC6090
		Ram Offset 0x180cc7290
		Virtual Method Slot: 8

	Method: Setup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE2B40
		Ram Offset 0x182ae3d40
		Virtual Method Slot: 10

	Method: Override:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE22C0
		Ram Offset 0x182ae34c0
		Virtual Method Slot: 6

		Parameter 0:
			Name: state
			Type: UnityEngine.Rendering.VolumeComponent
			Default Value: 
		Parameter 1:
			Name: interpFactor
			Type: System.Single
			Default Value: 
	Method: Render:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE2500
		Ram Offset 0x182ae3700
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
		File Offset 0x02AE21C0
		Ram Offset 0x182ae33c0
		Virtual Method Slot: 12

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02AE2C70
		Ram Offset 0x182ae3e70
		Virtual Method Slot: 65535
