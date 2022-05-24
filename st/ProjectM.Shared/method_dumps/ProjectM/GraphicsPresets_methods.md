Type: GraphicsPresets


	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsPresets
	static System.Void DefinePresets()
		ProjectM.GraphicsSettings graphicsSettings = new ProjectM.GraphicsSettings()
		graphicsSettings.DynamicResolutionQuality = 1
		graphicsSettings.ScreenShakeAmplitude = 1
		graphicsSettings.Brightness = 2.2
		graphicsSettings.FsrSharpness = 1
		graphicsSettings.FsrQualityMode = 257
		graphicsSettings.AntiAliasing = 2
		graphicsSettings.WindowMode = 1
		graphicsSettings.VerticalSync = True
		graphicsSettings.BloodEffectsEnabled = True

		graphicsSettings..ctor()
		ProjectM.GraphicsPresets.HighPreset = graphicsSettings
		ProjectM.GraphicsSettings graphicsSettings2 = new ProjectM.GraphicsSettings()
		graphicsSettings2.DynamicResolutionQuality = 1
		graphicsSettings2.ScreenShakeAmplitude = 1
		graphicsSettings2.Brightness = 2.2
		graphicsSettings2.FsrSharpness = 1
		graphicsSettings2.FsrQualityMode = 257
		graphicsSettings2.AntiAliasing = 2
		graphicsSettings2.WindowMode = 1
		graphicsSettings2.VerticalSync = True
		graphicsSettings2.BloodEffectsEnabled = True

		graphicsSettings2..ctor()
		 += 8
		ProjectM.GraphicsPresets.HighPreset = graphicsSettings2
		ProjectM.GraphicsSettings graphicsSettings3 = new ProjectM.GraphicsSettings()
		graphicsSettings3.DynamicResolutionQuality = 1
		graphicsSettings3.ScreenShakeAmplitude = 1
		graphicsSettings3.Brightness = 2.2
		graphicsSettings3.FsrSharpness = 1
		graphicsSettings3.FsrQualityMode = 257
		graphicsSettings3.AntiAliasing = 2
		graphicsSettings3.WindowMode = 1
		graphicsSettings3.VerticalSync = True
		graphicsSettings3.BloodEffectsEnabled = True

		graphicsSettings3..ctor()
		 += 16
		ProjectM.GraphicsPresets.HighPreset = graphicsSettings3
		ProjectM.GraphicsSettings highPreset = ProjectM.GraphicsPresets.HighPreset
		highPreset.FsrQualityMode = 1
		ProjectM.GraphicsSettings highPreset2 = ProjectM.GraphicsPresets.HighPreset
		highPreset2.ClothUpdateRate = 1
		ProjectM.GraphicsSettings highPreset3 = ProjectM.GraphicsPresets.HighPreset
		highPreset3.ClothQuality = 0
		ProjectM.GraphicsSettings highPreset4 = ProjectM.GraphicsPresets.HighPreset
		highPreset4.AntiAliasing = 2
		ProjectM.GraphicsSettings highPreset5 = ProjectM.GraphicsPresets.HighPreset
		highPreset5.ShadowQuality = 0
		ProjectM.GraphicsSettings highPreset6 = ProjectM.GraphicsPresets.HighPreset
		highPreset6.AmbientOcclusionQuality = 0
		ProjectM.GraphicsSettings highPreset7 = ProjectM.GraphicsPresets.HighPreset
		highPreset7.BloomQuality = 0
		ProjectM.GraphicsSettings highPreset8 = ProjectM.GraphicsPresets.HighPreset
		highPreset8.VolumetricsQuality = 0
		ProjectM.GraphicsSettings highPreset9 = ProjectM.GraphicsPresets.HighPreset
		highPreset9.HighQualityVegetation = True
		ProjectM.GraphicsSettings highPreset10 = ProjectM.GraphicsPresets.HighPreset
		highPreset10.LowQualityAtmosphere = False
		ProjectM.GraphicsSettings mediumPreset = ProjectM.GraphicsPresets.MediumPreset
		mediumPreset.FsrQualityMode = 3
		ProjectM.GraphicsSettings mediumPreset2 = ProjectM.GraphicsPresets.MediumPreset
		mediumPreset2.ClothUpdateRate = 2
		ProjectM.GraphicsSettings mediumPreset3 = ProjectM.GraphicsPresets.MediumPreset
		mediumPreset3.ClothQuality = 1
		ProjectM.GraphicsSettings mediumPreset4 = ProjectM.GraphicsPresets.MediumPreset
		mediumPreset4.AntiAliasing = 2
		ProjectM.GraphicsSettings mediumPreset5 = ProjectM.GraphicsPresets.MediumPreset
		mediumPreset5.ShadowQuality = 1
		ProjectM.GraphicsSettings mediumPreset6 = ProjectM.GraphicsPresets.MediumPreset
		mediumPreset6.AmbientOcclusionQuality = 1
		ProjectM.GraphicsSettings mediumPreset7 = ProjectM.GraphicsPresets.MediumPreset
		mediumPreset7.BloomQuality = 1
		ProjectM.GraphicsSettings mediumPreset8 = ProjectM.GraphicsPresets.MediumPreset
		mediumPreset8.VolumetricsQuality = 1
		ProjectM.GraphicsSettings mediumPreset9 = ProjectM.GraphicsPresets.MediumPreset
		mediumPreset9.HighQualityVegetation = True
		ProjectM.GraphicsSettings mediumPreset10 = ProjectM.GraphicsPresets.MediumPreset
		mediumPreset10.LowQualityAtmosphere = False
		ProjectM.GraphicsSettings lowPreset = ProjectM.GraphicsPresets.LowPreset
		lowPreset.FsrQualityMode = 4
		ProjectM.GraphicsSettings lowPreset2 = ProjectM.GraphicsPresets.LowPreset
		lowPreset2.ClothUpdateRate = 3
		ProjectM.GraphicsSettings lowPreset3 = ProjectM.GraphicsPresets.LowPreset
		lowPreset3.ClothQuality = 2
		ProjectM.GraphicsSettings lowPreset4 = ProjectM.GraphicsPresets.LowPreset
		lowPreset4.AntiAliasing = 2
		ProjectM.GraphicsSettings lowPreset5 = ProjectM.GraphicsPresets.LowPreset
		lowPreset5.ShadowQuality = 2
		ProjectM.GraphicsSettings lowPreset6 = ProjectM.GraphicsPresets.LowPreset
		lowPreset6.AmbientOcclusionQuality = 2
		ProjectM.GraphicsSettings lowPreset7 = ProjectM.GraphicsPresets.LowPreset
		lowPreset7.BloomQuality = 2
		ProjectM.GraphicsSettings lowPreset8 = ProjectM.GraphicsPresets.LowPreset
		lowPreset8.VolumetricsQuality = 2
		ProjectM.GraphicsSettings lowPreset9 = ProjectM.GraphicsPresets.LowPreset
		lowPreset9.HighQualityVegetation = False
		ProjectM.GraphicsSettings lowPreset10 = ProjectM.GraphicsPresets.LowPreset
		lowPreset10.LowQualityAtmosphere = True
		. = 1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsPresets
	static ProjectM.PresetMode GetCurrentPreset(ProjectM.GraphicsSettings settings)
		 += 16

		ProjectM.GraphicsPresets.CopyNonPresetSettings()
		ProjectM.GraphicsSettings lowPreset = ProjectM.GraphicsPresets.LowPreset

		System.Boolean boolean = settings.Equals(lowPreset) //(GraphicsSettings other)

		if (boolean == False)
		     += 8

		    ProjectM.GraphicsPresets.CopyNonPresetSettings()
		    ProjectM.GraphicsSettings mediumPreset = ProjectM.GraphicsPresets.MediumPreset

		    System.Boolean boolean2 = settings.Equals(mediumPreset) //(GraphicsSettings other)

		    if (boolean2 == False)

		        ProjectM.GraphicsPresets.CopyNonPresetSettings()
		        ProjectM.GraphicsSettings highPreset = ProjectM.GraphicsPresets.HighPreset

		        System.Boolean boolean3 = settings.Equals(highPreset) //(GraphicsSettings other)
		        System.Int64 local14 = 3
		        return local14
		    endif
            
		    System.Int64 local15 = 1
		    return local15
		endif
        
		System.Int64 local16 = 2
		return local16
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsPresets
	static System.Void CopyNonPresetSettings(ProjectM.GraphicsSettings settings, ProjectM.GraphicsSettings& preset)
		System.Boolean bloodEffectsEnabled = settings.BloodEffectsEnabled
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsPresets
	static System.Void CopyPreset(ProjectM.GraphicsSettings& settings, ProjectM.PresetMode mode)
		System.Int32 local2 = mode.value__

		if (local2 != 0)

		    if (local2 != 0)

		        if (local2 == 1)
		            ProjectM.GraphicsSettings lowPreset = ProjectM.GraphicsPresets.LowPreset
		        else
		            ProjectM.GraphicsSettings mediumPreset = ProjectM.GraphicsPresets.MediumPreset
		        else
		            ProjectM.GraphicsSettings highPreset = ProjectM.GraphicsPresets.HighPreset
		        endif
                
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsPresets
	static System.Void .cctor()


