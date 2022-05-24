Type: LineOfSightVision:
	Base Class: 
		UnityEngine.Rendering.HighDefinition.CustomPostProcessVolumeComponent

	Interfaces:
		UnityEngine.Rendering.HighDefinition.IPostProcessComponent

	Static Field: kShaderName
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: Hidden/Shader/LineOfSightVision

	Field: intensity
		Type: UnityEngine.Rendering.ClampedFloatParameter
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FadeDistanceStart
		Type: UnityEngine.Rendering.FloatParameter
		Offset in Defining Type: 0x48
		Has Default: False

	Field: FadeDistanceEnd
		Type: UnityEngine.Rendering.FloatParameter
		Offset in Defining Type: 0x50
		Has Default: False

	Field: m_Material
		Type: UnityEngine.Material
		Offset in Defining Type: 0x58
		Has Default: False

	Method: IsActive:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x049E3D10
		Ram Offset 0x1849e4910
		Virtual Method Slot: 13

	Method: get_injectionPoint:
		Accessibility: Public
		Return Type: UnityEngine.Rendering.HighDefinition.CustomPostProcessInjectionPoint
		File Offset 0x0061B9F0
		Ram Offset 0x18061c5f0
		Virtual Method Slot: 8

	Method: Setup:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E3FA0
		Ram Offset 0x1849e4ba0
		Virtual Method Slot: 10

	Method: Render:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E3DB0
		Ram Offset 0x1849e49b0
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
		File Offset 0x049E3CB0
		Ram Offset 0x1849e48b0
		Virtual Method Slot: 12

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049E40C0
		Ram Offset 0x1849e4cc0
		Virtual Method Slot: 65535
