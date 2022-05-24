Type: ProjectM.GraphicsSettingsManager:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _PostProcessVolumeProfile
		Type: UnityEngine.Rendering.VolumeProfile
		Offset in Defining Type: 0x7459F3C
		Has Default: False

	Method: InitializeGlobalSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9B450
		Ram Offset 0x181f9c650
		Virtual Method Slot: 65535

	Method: InitializeGameSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9B2D0
		Ram Offset 0x181f9c4d0
		Virtual Method Slot: 65535

	Method: TryApplyGameSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9C550
		Ram Offset 0x181f9d750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: settings
			Type: ProjectM.GraphicsSettings
			Default Value: 
		Parameter 1:
			Name: reinstantiateHybridModels
			Type: System.Boolean
			Default Value: False
	Method: SetBrightness:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F9BC20
		Ram Offset 0x181f9ce20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: SetHighQualityVegetation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F9C0B0
		Ram Offset 0x181f9d2b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: SetLowQualityAtmosphere:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F9C140
		Ram Offset 0x181f9d340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: SetFullscreenMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9C020
		Ram Offset 0x181f9d220
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fullScreenMode
			Type: UnityEngine.FullScreenMode
			Default Value: 
	Method: SetResolution:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9C270
		Ram Offset 0x181f9d470
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resolution
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: SetResolution:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9C250
		Ram Offset 0x181f9d450
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resolution
			Type: Unity.Mathematics.int2
			Default Value: 
		Parameter 1:
			Name: fullScreenMode
			Type: UnityEngine.FullScreenMode
			Default Value: 
	Method: SetResolution:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9C2A0
		Ram Offset 0x181f9d4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: width
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: height
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: fullScreenMode
			Type: UnityEngine.FullScreenMode
			Default Value: 
	Method: SetClothQuality:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F9BC70
		Ram Offset 0x181f9ce70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
		Parameter 1:
			Name: respawnHybridModels
			Type: System.Boolean
			Default Value: 
	Method: SetClothUpdateRate:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F9BDA0
		Ram Offset 0x181f9cfa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clothUpdateRate
			Type: ProjectM.ClothUpdateSpeed
			Default Value: 
	Method: GetDynamicResolutionScale:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x01F9B270
		Ram Offset 0x181f9c470
		Virtual Method Slot: 65535

	Method: _TryGetVolumeProfile:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01F9D490
		Ram Offset 0x181f9e690
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volumeProfile
			Type: UnityEngine.Rendering.VolumeProfile
			Default Value: 
	Method: SetAntiAliasingMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9B8B0
		Ram Offset 0x181f9cab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newMode
			Type: ProjectM.AntiAliasingMode
			Default Value: 
	Method: SetAmbientOcclusionQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9B530
		Ram Offset 0x181f9c730
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: SetShadowQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9C370
		Ram Offset 0x181f9d570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: SetVolumetricFogQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9C410
		Ram Offset 0x181f9d610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: GetVolumetricsState:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01F9B2A0
		Ram Offset 0x181f9c4a0
		Virtual Method Slot: 65535

	Method: SetBloomQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9B9F0
		Ram Offset 0x181f9cbf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: SetVerticalSync:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9C400
		Ram Offset 0x181f9d600
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: SetMotionBlur:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9C1F0
		Ram Offset 0x181f9d3f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: SetDepthOfField:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9BE20
		Ram Offset 0x181f9d020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: TryApplyGraphicsSettingsToCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9CF50
		Ram Offset 0x181f9e150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 
		Parameter 1:
			Name: volume
			Type: UnityEngine.Rendering.Volume
			Default Value: 
		Parameter 2:
			Name: settings
			Type: ProjectM.GraphicsSettings
			Default Value: 
	Method: SetAntiAliasingModeForCamera:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F9B760
		Ram Offset 0x181f9c960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 
		Parameter 1:
			Name: newMode
			Type: ProjectM.AntiAliasingMode
			Default Value: 
	Method: SetAmbientOcclusionQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9B640
		Ram Offset 0x181f9c840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: UnityEngine.Rendering.Volume
			Default Value: 
		Parameter 1:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: SetBloomQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9BB00
		Ram Offset 0x181f9cd00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volume
			Type: UnityEngine.Rendering.Volume
			Default Value: 
		Parameter 1:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: ActiveTAA:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01F9B1F0
		Ram Offset 0x181f9c3f0
		Virtual Method Slot: 65535

	Method: GetDynResForQualityMode:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x01F9B220
		Ram Offset 0x181f9c420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.FSRQualityMode
			Default Value: 
	Method: TurnOffFSR:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9D260
		Ram Offset 0x181f9e460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sharpness
			Type: System.Single
			Default Value: 
	Method: TurnOnFSR:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01F9D350
		Ram Offset 0x181f9e550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.FSRQualityMode
			Default Value: 
		Parameter 1:
			Name: sharpness
			Type: System.Single
			Default Value: 
	Method: SetFSRQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F9BE80
		Ram Offset 0x181f9d080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.FSRQualityMode
			Default Value: 