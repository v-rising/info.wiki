Type: ProjectM.GraphicsSettingsManager:
	Base Class: 
		System.Object

	Interfaces:

	Static Field: _PostProcessVolumeProfile
		Type: UnityEngine.Rendering.VolumeProfile
		Offset in Defining Type: 0x2D4BBF
		Has Default: False

	Method: InitializeGlobalSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486FDB0
		Ram Offset 0x1848709b0
		Virtual Method Slot: 65535

	Method: InitializeGameSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486FC30
		Ram Offset 0x184870830
		Virtual Method Slot: 65535

	Method: TryApplyGameSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870EB0
		Ram Offset 0x184871ab0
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
		File Offset 0x04870580
		Ram Offset 0x184871180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: SetHighQualityVegetation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04870A10
		Ram Offset 0x184871610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: SetLowQualityAtmosphere:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04870AA0
		Ram Offset 0x1848716a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: SetFullscreenMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870980
		Ram Offset 0x184871580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fullScreenMode
			Type: UnityEngine.FullScreenMode
			Default Value: 
	Method: SetResolution:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870BD0
		Ram Offset 0x1848717d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: resolution
			Type: Unity.Mathematics.int2
			Default Value: 
	Method: SetResolution:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870BB0
		Ram Offset 0x1848717b0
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
		File Offset 0x04870C00
		Ram Offset 0x184871800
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
		File Offset 0x048705D0
		Ram Offset 0x1848711d0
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
		File Offset 0x04870700
		Ram Offset 0x184871300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: clothUpdateRate
			Type: ProjectM.ClothUpdateSpeed
			Default Value: 
	Method: GetDynamicResolutionScale:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0486FBD0
		Ram Offset 0x1848707d0
		Virtual Method Slot: 65535

	Method: _TryGetVolumeProfile:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04871DF0
		Ram Offset 0x1848729f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: volumeProfile
			Type: UnityEngine.Rendering.VolumeProfile
			Default Value: 
	Method: SetAntiAliasingMode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870210
		Ram Offset 0x184870e10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newMode
			Type: ProjectM.AntiAliasingMode
			Default Value: 
	Method: SetAmbientOcclusionQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0486FE90
		Ram Offset 0x184870a90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: SetShadowQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870CD0
		Ram Offset 0x1848718d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: SetVolumetricFogQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870D70
		Ram Offset 0x184871970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: GetVolumetricsState:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0486FC00
		Ram Offset 0x184870800
		Virtual Method Slot: 65535

	Method: SetBloomQuality:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870350
		Ram Offset 0x184870f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newQuality
			Type: ProjectM.QualitySetting
			Default Value: 
	Method: SetVerticalSync:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870D60
		Ram Offset 0x184871960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: SetMotionBlur:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870B50
		Ram Offset 0x184871750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: SetDepthOfField:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04870780
		Ram Offset 0x184871380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: System.Boolean
			Default Value: 
	Method: TryApplyGraphicsSettingsToCamera:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x048718B0
		Ram Offset 0x1848724b0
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
		File Offset 0x048700C0
		Ram Offset 0x184870cc0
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
		File Offset 0x0486FFA0
		Ram Offset 0x184870ba0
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
		File Offset 0x04870460
		Ram Offset 0x184871060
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
		File Offset 0x0486FB50
		Ram Offset 0x184870750
		Virtual Method Slot: 65535

	Method: GetDynResForQualityMode:
		Accessibility: Private
		Return Type: System.Single
		File Offset 0x0486FB80
		Ram Offset 0x184870780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.FSRQualityMode
			Default Value: 
	Method: TurnOffFSR:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04871BC0
		Ram Offset 0x1848727c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sharpness
			Type: System.Single
			Default Value: 
	Method: TurnOnFSR:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04871CB0
		Ram Offset 0x1848728b0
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
		File Offset 0x048707E0
		Ram Offset 0x1848713e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: mode
			Type: ProjectM.FSRQualityMode
			Default Value: 