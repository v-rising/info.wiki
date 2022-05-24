Type: GraphicsSettingsManager


	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void InitializeGlobalSettings()
		ulong local0 = 0
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings

		if (graphicSettings.Resolution != 0)

		    if ( == 0)
		    endif
            

		    UnityEngine.Resolution currentResolution = UnityEngine.Screen.currentResolution
		    System.Int32 m_RefreshRate = currentResolution.m_RefreshRate

		    [instruction error - managed method being called is null]

		    UnityEngine.Resolution currentResolution2 = UnityEngine.Screen.currentResolution
		    System.Int32 m_RefreshRate2 = currentResolution2.m_RefreshRate

		    [instruction error - managed method being called is null]
		    graphicSettings.Resolution = m_RefreshRate
		endif
        
		Unity.Mathematics.int2 resolution = graphicSettings.Resolution
		System.Int32 local15 = resolution.x

		ProjectM.GraphicsSettingsManager.SetResolution()
		ulong local16 = 0
		System.Boolean local17 = graphicSettings.VerticalSync != local16

		UnityEngine.QualitySettings.vSyncCount = local17
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void InitializeGameSettings()
		ulong local0 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings

		UnityEngine.GameObject gameObject = UnityEngine.GameObject.Find("/SceneLightingGameObjects/Scene PostProcess") //(String name)
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(gameObject, local6) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Rendering.Volume component = gameObject.GetComponent<UnityEngine.Rendering.Volume>()

		    UnityEngine.Rendering.VolumeProfile profile = component.profile
		    . = profile
		endif
        
		ulong local12 = 0

		ProjectM.GraphicsSettingsManager.TryApplyGameSettings(graphicSettings, local12) //(GraphicsSettings settings, Boolean reinstantiateHybridModels)
		UnityEngine.Rendering.PerformDynamicRes performDynamicRes = new UnityEngine.Rendering.PerformDynamicRes()
		ulong local15 = 0

		performDynamicRes..ctor(local15, {'GetDynamicResolutionScale' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		System.Int32 1 = 1

		UnityEngine.Rendering.DynamicResolutionHandler.SetDynamicResScaler(performDynamicRes, 1) //(PerformDynamicRes scaler, DynamicResScalePolicyType scalerType)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void TryApplyGameSettings(ProjectM.GraphicsSettings settings, System.Boolean reinstantiateHybridModels)
		System.Byte antiAliasing = settings.AntiAliasing
		ulong local3 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(main, local6) //(Object x, Object y)
		ulong local8 = 0

		if (boolean != False)
		else
		    ulong local9 = 0

		    UnityEngine.Camera main2 = UnityEngine.Camera.main

		    UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData component = main2.GetComponent<UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData>()
		endif
        
		ulong local13 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local13) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_184871BEC
        endif

		if (antiAliasing == constant19)
            goto INSN_184871BE0
        endif

		if (antiAliasing == constant19)
            goto INSN_184871BCE
        endif

		if (antiAliasing == constant19)
            goto INSN_184871BBC
        endif

		if (antiAliasing != constant20)
            goto INSN_184871BEC
        endif
		component.antialiasing = 3

		INSN_184871BBC:
		component.antialiasing = 2

		INSN_184871BCE:
		component.antialiasing = 1

		INSN_184871BE0:
		component.antialiasing = local8

		INSN_184871BEC:
		System.Byte shadowQuality = settings.ShadowQuality

		if (shadowQuality == constant27)
            goto INSN_184871C28
        endif

		if (shadowQuality == constant27)
            goto INSN_184871C21
        endif

		if (shadowQuality != constant28)
            goto INSN_184871C34
        endif

		INSN_184871C21:

		INSN_184871C28:
		System.Int64 local18 = 2

		UnityEngine.QualitySettings.SetQualityLevel(local18) //(Int32 index)

		INSN_184871C34:
		System.Boolean local20 = shadowQuality == constant35
		UnityEngine.Rendering.HighDefinition.VisionManager._OnlySunblockerShadows = local20
		System.Byte bloomQuality = settings.BloomQuality

		System.Boolean boolean3 = ProjectM.GraphicsSettingsManager._TryGetVolumeProfile(local8) //(VolumeProfile& volumeProfile)

		if (boolean3 == False)
            goto INSN_184871D12
        endif

		System.Boolean boolean4 = local8.TryGet<UnityEngine.Rendering.HighDefinition.Bloom>(local8) //(T& component)

		if (boolean4 == False)
            goto INSN_184871D12
        endif

		if (bloomQuality == constant45)
            goto INSN_184871D83
        endif

		if (bloomQuality == constant45)
            goto INSN_184871D5A
        endif

		if (bloomQuality != constant46)
            goto INSN_184871D12
        endif
		  = local8.
		ulong local25 = 0

		bloomQuality.Override(local25) //(T x)

		INSN_184871D12:
		System.Byte volumetricsQuality = settings.VolumetricsQuality

		if (volumetricsQuality == constant53)
            goto INSN_184871DB4
        endif

		if (volumetricsQuality == constant53)
            goto INSN_184871DAF
        endif

		if (volumetricsQuality != constant54)
            goto INSN_184871DB4
        endif

		INSN_184871D5A:
		  = local8.

		INSN_184871D83:
		  = local8.

		INSN_184871DAF:
		System.Int64 local30 = 1

		INSN_184871DB4:
		ulong local31 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		System.Boolean local34 = graphicSettings.VolumetricsQuality != constant63
		UnityEngine.Rendering.HighDefinition.VisionManager._EnableVolumetrics = local34

		UnityEngine.Rendering.HighDefinition.HDRenderPipeline.SetVolumetricFogQuality(local30) //(Int32 quality)
		. = 1
		System.Byte clothQuality = settings.ClothQuality

		if (clothQuality == constant88)
            goto INSN_184871EF2
        endif

		if (clothQuality == constant88)
            goto INSN_184871EEE
        endif

		if (clothQuality != constant89)
            goto INSN_184871EF4
        endif

		INSN_184871EEE:

		INSN_184871EF2:
		System.Int64 local40 = 1

		INSN_184871EF4:
		UnityEngine.Rendering.HighDefinition.VisionManager._ClothQualityFlag = local40

		if (reinstantiateHybridModels == False)
            goto INSN_184871F86
        endif
		System.Int64 local42 = 1

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", local42) //(String name, Boolean includeInactive)

		if (world == 0)
            goto INSN_184871F86
        endif

		ProjectM.Hybrid.HybridModelSystem existingSystem = world.GetExistingSystem<ProjectM.Hybrid.HybridModelSystem>()

		if (existingSystem == 0)
            goto INSN_184871F86
        endif
		existingSystem._ForceReInstantiateOfAllModels = True

		UnityEngine.Debug.Log("Reinstantiating all spawned models") //(Object message)

		INSN_184871F86:
		System.Byte clothUpdateRate = settings.ClothUpdateRate

		if (clothUpdateRate == constant108)
            goto INSN_184871FCF
        endif

		if (clothUpdateRate == constant108)
            goto INSN_184871FD4
        endif

		if (clothUpdateRate == constant108)
            goto INSN_184871FC8
        endif

		if (clothUpdateRate != constant109)
            goto INSN_184871FD4
        endif

		INSN_184871FC8:

		INSN_184871FCF:
		System.Int64 local49 = 180

		INSN_184871FD4:

		MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		MagicaCloth.UpdateTimeManager updateTime = instance.updateTime
		updateTime.updatePerSeccond = local49
		System.Byte ambientOcclusionQuality = settings.AmbientOcclusionQuality

		System.Boolean boolean5 = ProjectM.GraphicsSettingsManager._TryGetVolumeProfile(local8) //(VolumeProfile& volumeProfile)

		if (boolean5 == False)
            goto INSN_1848720A4
        endif

		System.Boolean boolean6 = local8.TryGet<UnityEngine.Rendering.HighDefinition.AmbientOcclusion>(local8) //(T& component)

		if (boolean6 == False)
            goto INSN_1848720A4
        endif

		if (ambientOcclusionQuality == constant122)
            goto INSN_1848723D6
        endif

		if (ambientOcclusionQuality == constant122)
            goto INSN_1848723AA
        endif

		if (ambientOcclusionQuality != constant123)
            goto INSN_1848720A4
        endif
		  = local8.
		ulong local56 = 0

		ambientOcclusionQuality.Override(local56) //(T x)

		INSN_1848720A4:
		System.Boolean local57 = settings.VerticalSync != local8

		UnityEngine.QualitySettings.vSyncCount = local57
		System.Boolean motionBlur = settings.MotionBlur
		UnityEngine.Rendering.HighDefinition.StunlockSettings.MotionBlurEnabled = motionBlur
		System.Boolean depthOfField = settings.DepthOfField
		UnityEngine.Rendering.HighDefinition.StunlockSettings.DepthOfFieldEnabled = depthOfField
		System.Boolean highQualityVegetation = settings.HighQualityVegetation
		System.Boolean local62 = highQualityVegetation == False
		System.Boolean local63 = highQualityVegetation == False

		UnityEngine.PlayerPrefs.SetInt("Settings.Graphics.DisableBatchedFluff", local63) //(String key, Int32 value)
		System.Int64 local66 = 1

		Unity.Entities.World world2 = ProjectM.WorldUtility.FindWorld("Client_0", local66) //(String name, Boolean includeInactive)

		if (world2 == 0)
            goto INSN_1848721DB
        endif

		ProjectM.Terrain.FluffDisableUpdateSystem existingSystem2 = world2.GetExistingSystem<ProjectM.Terrain.FluffDisableUpdateSystem>()

		if (existingSystem2 == 0)
            goto INSN_1848721DB
        endif
		existingSystem2._ShouldDisableFluffUpdate = True
		existingSystem2._ShouldDisableFluffSetting = local62

		INSN_1848721DB:
		System.Boolean lowQualityAtmosphere = settings.LowQualityAtmosphere
		ulong local70 = 0
		UnityEngine.Rendering.HighDefinition.HDRenderPipeline.m_UseLowQualityAtmosphere = lowQualityAtmosphere
		System.Byte fsrQualityMode = settings.FsrQualityMode

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings2 = clientSettings2.GraphicSettings
		System.Single fsrSharpness = graphicSettings2.FsrSharpness
		ulong local75 = 0

		ProjectM.ClientSettings clientSettings3 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings3 = clientSettings3.GraphicSettings

		if (graphicSettings3.AntiAliasing != constant177)
            goto INSN_184872442
        endif

		if (fsrQualityMode == constant178)
            goto INSN_184872442
        endif
		System.Int64 local79 = 1

		UnityEngine.Rendering.HighDefinition.HDRenderPipeline.SetFSRParameters(fsrSharpness, local79) //(Single sharpness, Boolean useMipBias)
		ulong local80 = 0
		. = 4

		ProjectM.ClientSettings clientSettings4 = ProjectM.SettingsManager.ClientSettings

		if (fsrQualityMode == constant199)
            goto INSN_18487241E
        endif

		if (fsrQualityMode == constant199)
            goto INSN_184872416
        endif

		if (fsrQualityMode == constant199)
            goto INSN_18487240C
        endif

		if (fsrQualityMode == constant199)
            goto INSN_184872402
        endif

		if (fsrQualityMode != constant200)
            goto INSN_18487241E
        endif

		INSN_1848723AA:
		  = local8.

		INSN_1848723D6:
		  = local8.
		System.Int64 local84 = 2

		INSN_184872402:

		INSN_18487240C:

		INSN_184872416:

		INSN_18487241E:
		ulong local85 = 0
		local84. = constant210

		ProjectM.ClientSettings clientSettings5 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings4 = clientSettings5.GraphicSettings
		graphicSettings4.FsrQualityMode = fsrQualityMode

		INSN_184872442:

		ProjectM.GraphicsSettingsManager.TurnOffFSR(fsrSharpness) //(Single sharpness)
		System.Single brightness = settings.Brightness

		UnityEngine.Shader.SetGlobalFloat("_g_GammaCorrection", brightness) //(String name, Single value)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetBrightness(System.Single newValue)

		UnityEngine.Shader.SetGlobalFloat("_g_GammaCorrection", newValue) //(String name, Single value)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetHighQualityVegetation(System.Boolean newValue)

		UnityEngine.PlayerPrefs.SetInt("Settings.Graphics.DisableBatchedFluff", newValue) //(String key, Int32 value)

		Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", True) //(String name, Boolean includeInactive)

		if (world != 0)

		    ProjectM.Terrain.FluffDisableUpdateSystem existingSystem = world.GetExistingSystem<ProjectM.Terrain.FluffDisableUpdateSystem>()

		    if (existingSystem != 0)
		        existingSystem._ShouldDisableFluffUpdate = True
		        existingSystem._ShouldDisableFluffSetting = newValue
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetLowQualityAtmosphere(System.Boolean newValue)
		UnityEngine.Rendering.HighDefinition.HDRenderPipeline.m_UseLowQualityAtmosphere = newValue
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetFullscreenMode(UnityEngine.FullScreenMode fullScreenMode)
		ulong local1 = 0
		System.Int32 local2 = fullScreenMode.value__

		UnityEngine.Resolution currentResolution = UnityEngine.Screen.currentResolution
		System.Int32 m_RefreshRate = currentResolution.m_RefreshRate

		[instruction error - managed method being called is null]

		UnityEngine.Resolution currentResolution2 = UnityEngine.Screen.currentResolution
		System.Int32 m_RefreshRate2 = currentResolution2.m_RefreshRate

		[instruction error - managed method being called is null]
		System.Int32 local12 = currentResolution2.m_Width

		ProjectM.GraphicsSettingsManager.SetResolution()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetResolution(Unity.Mathematics.int2 resolution)
		ulong local1 = 0

		UnityEngine.FullScreenMode fullScreenMode = UnityEngine.Screen.fullScreenMode
		System.Int32 local4 = fullScreenMode.value__
		System.Int32 local5 = resolution.x

		ProjectM.GraphicsSettingsManager.SetResolution()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetResolution(Unity.Mathematics.int2 resolution, UnityEngine.FullScreenMode fullScreenMode)
		System.Int32 local2 = fullScreenMode.value__
		System.Int32 local4 = resolution.x

		ProjectM.GraphicsSettingsManager.SetResolution()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetResolution(System.Int32 width, System.Int32 height, UnityEngine.FullScreenMode fullScreenMode)
		ulong local3 = 0
		System.Int32 local5 = fullScreenMode.value__

		UnityEngine.Resolution currentResolution = UnityEngine.Screen.currentResolution
		System.Int32 m_RefreshRate = currentResolution.m_RefreshRate

		[instruction error - managed method being called is null]

		UnityEngine.Resolution currentResolution2 = UnityEngine.Screen.currentResolution
		System.Int32 m_RefreshRate2 = currentResolution2.m_RefreshRate

		[instruction error - managed method being called is null]
		ulong local14 = 0

		UnityEngine.FullScreenMode fullScreenMode = UnityEngine.Screen.fullScreenMode

		if (local5 == fullScreenMode)

		    if (1 != 0)
		    endif
            

		    UnityEngine.Screen.SetResolution()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetClothQuality(ProjectM.QualitySetting newQuality, System.Boolean respawnHybridModels)

		if (newQuality != constant8)

		    if (newQuality != constant8)

		        if (newQuality == constant9)
		        else
		        else
		            System.Int64 local5 = 1
		        endif
                
		        UnityEngine.Rendering.HighDefinition.VisionManager._ClothQualityFlag = local5

		        if (respawnHybridModels == False)
                    goto INSN_1848712E4
                endif
		        System.Int64 local7 = 1

		        Unity.Entities.World world = ProjectM.WorldUtility.FindWorld("Client_0", local7) //(String name, Boolean includeInactive)

		        if (world == 0)
                    goto INSN_1848712E4
                endif

		        ProjectM.Hybrid.HybridModelSystem existingSystem = world.GetExistingSystem<ProjectM.Hybrid.HybridModelSystem>()

		        if (existingSystem == 0)
                    goto INSN_1848712E4
                endif
		        existingSystem._ForceReInstantiateOfAllModels = True

		        UnityEngine.Debug.Log("Reinstantiating all spawned models") //(Object message)

		        INSN_1848712E4:
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetClothUpdateRate(ProjectM.ClothUpdateSpeed clothUpdateRate)
		System.Int32 local1 = clothUpdateRate.value__

		if (local1 != 0)

		    if (local1 == 0)
                goto INSN_184871351
            endif

		    if (local1 != 0)

		        if (local1 == 1)
		        else
		        else
		            System.Int64 local4 = 180
		        endif
                

		        MagicaCloth.MagicaPhysicsManager instance = MagicaCloth.CreateSingleton`1<MagicaCloth.MagicaPhysicsManager>.Instance
		        MagicaCloth.UpdateTimeManager updateTime = instance.updateTime
		        updateTime.updatePerSeccond = local4
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Single GetDynamicResolutionScale()
		ulong local0 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		System.Single dynamicResolutionQuality = graphicSettings.DynamicResolutionQuality
		return dynamicResolutionQuality
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Boolean _TryGetVolumeProfile(UnityEngine.Rendering.VolumeProfile& volumeProfile)
		  = .

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		      = .
		else
		    ulong local4 = 0
		endif
        
		volumeProfile. = local4

		System.Boolean boolean2 = UnityEngine.Object.op_Inequality()
		return boolean2



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetAntiAliasingMode(ProjectM.AntiAliasingMode newMode)
		System.Int32 local1 = newMode.value__
		ulong local2 = 0

		UnityEngine.Camera main = UnityEngine.Camera.main
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(main, local5) //(Object x, Object y)

		if (boolean != False)
		else
		    ulong local8 = 0

		    UnityEngine.Camera main2 = UnityEngine.Camera.main

		    UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData component = main2.GetComponent<UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData>()
		endif
        
		ulong local12 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local12) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_184870EF1
        endif

		if (local1 == 0)
            goto INSN_184870F2A
        endif

		if (local1 == 0)
            goto INSN_184870F13
        endif

		if (local1 == 0)
            goto INSN_184870EFC
        endif

		if (local1 != 1)
            goto INSN_184870EF1
        endif
		component.antialiasing = 3

		INSN_184870EF1:
		return

		INSN_184870EFC:
		. = 2
		return

		INSN_184870F13:
		. = 1
		return

		INSN_184870F2A:
		. = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetAmbientOcclusionQuality(ProjectM.QualitySetting newQuality)
		ulong local1 = 0

		System.Boolean boolean = ProjectM.GraphicsSettingsManager._TryGetVolumeProfile(local1) //(VolumeProfile& volumeProfile)

		if (boolean != False)

		    System.Boolean boolean2 = local1.TryGet<UnityEngine.Rendering.HighDefinition.AmbientOcclusion>(local1) //(T& component)

		    if (boolean2 != False)

		        if (newQuality == constant11)
                    goto INSN_184870B62
                endif

		        if (newQuality == constant11)
                    goto INSN_184870B38
                endif

		        if (newQuality == constant12)
		              = local1.
		            ulong local5 = 0

		            newQuality.Override(local5) //(T x)
		        endif
                
		        return

		        INSN_184870B38:
		          = local1.
		        System.Int64 local6 = 1

		        .Override(local6) //(T x)
		        return

		        INSN_184870B62:
		          = local1.
		        System.Int64 local7 = 2

		        .Override(local7) //(T x)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetShadowQuality(ProjectM.QualitySetting newQuality)

		if (newQuality != constant4)

		    if (newQuality != constant4)

		        if (newQuality == constant5)
		        else
		        else
		            System.Int64 local3 = 2
		        endif
                

		        UnityEngine.QualitySettings.SetQualityLevel(local3) //(Int32 index)
		    endif
            
		    System.Boolean local5 = newQuality == constant13
		    UnityEngine.Rendering.HighDefinition.VisionManager._OnlySunblockerShadows = local5
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetVolumetricFogQuality(ProjectM.QualitySetting newQuality)

		if (newQuality != constant5)

		    if (newQuality != constant5)

		        if (newQuality == constant6)
		        else
		            System.Int64 local3 = 1
		        endif
                
		        ulong local4 = 0

		        ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		        ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		        System.Boolean local7 = graphicSettings.VolumetricsQuality != constant9
		        UnityEngine.Rendering.HighDefinition.VisionManager._EnableVolumetrics = local7

		        UnityEngine.Rendering.HighDefinition.HDRenderPipeline.SetVolumetricFogQuality(local3) //(Int32 quality)
		        . = 1
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Boolean GetVolumetricsState()
		ulong local0 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		System.Boolean local3 = graphicSettings.VolumetricsQuality != constant3
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetBloomQuality(ProjectM.QualitySetting newQuality)
		ulong local1 = 0

		System.Boolean boolean = ProjectM.GraphicsSettingsManager._TryGetVolumeProfile(local1) //(VolumeProfile& volumeProfile)

		if (boolean != False)

		    System.Boolean boolean2 = local1.TryGet<UnityEngine.Rendering.HighDefinition.Bloom>(local1) //(T& component)

		    if (boolean2 != False)

		        if (newQuality == constant11)
                    goto INSN_184871022
                endif

		        if (newQuality == constant11)
                    goto INSN_184870FF8
                endif

		        if (newQuality == constant12)
		              = local1.
		            ulong local5 = 0

		            newQuality.Override(local5) //(T x)
		        endif
                
		        return

		        INSN_184870FF8:
		          = local1.
		        System.Int64 local6 = 1

		        .Override(local6) //(T x)
		        return

		        INSN_184871022:
		          = local1.
		        System.Int64 local7 = 2

		        .Override(local7) //(T x)
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetVerticalSync(System.Boolean newValue)

		UnityEngine.QualitySettings.vSyncCount = newValue
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetMotionBlur(System.Boolean newValue)
		UnityEngine.Rendering.HighDefinition.StunlockSettings.MotionBlurEnabled = newValue
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetDepthOfField(System.Boolean newValue)
		UnityEngine.Rendering.HighDefinition.StunlockSettings.DepthOfFieldEnabled = newValue
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void TryApplyGraphicsSettingsToCamera(UnityEngine.Camera& camera, UnityEngine.Rendering.Volume& volume, ProjectM.GraphicsSettings settings)
		System.Byte antiAliasing = settings.AntiAliasing

		System.Boolean boolean = UnityEngine.Object.op_Equality()
		ulong local7 = 0

		if (boolean != False)
		else

		    UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData component = .GetComponent<UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData>()
		endif
        
		ulong local10 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local10) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_1848725DC
        endif

		if (antiAliasing == constant21)
            goto INSN_1848725D0
        endif

		if (antiAliasing == constant21)
            goto INSN_1848725BE
        endif

		if (antiAliasing == constant21)
            goto INSN_1848725AC
        endif

		if (antiAliasing != constant22)
            goto INSN_1848725DC
        endif
		component.antialiasing = 3

		INSN_1848725AC:
		component.antialiasing = 2

		INSN_1848725BE:
		component.antialiasing = 1

		INSN_1848725D0:
		component.antialiasing = local7

		INSN_1848725DC:
		System.Byte bloomQuality = settings.BloomQuality

		UnityEngine.Rendering.VolumeProfile profile = .profile

		System.Boolean boolean3 = profile.TryGet<UnityEngine.Rendering.HighDefinition.Bloom>(local7) //(T& component)

		if (boolean3 == False)
            goto INSN_1848726BF
        endif

		if (bloomQuality == constant36)
            goto INSN_184872693
        endif

		if (bloomQuality == constant36)
            goto INSN_184872671
        endif

		if (bloomQuality != constant37)
            goto INSN_1848726BF
        endif
		  = local7.

		INSN_184872671:
		  = local7.

		INSN_184872693:
		  = local7.
		System.Int64 local18 = 2

		bloomQuality.Override(local18) //(T x)

		INSN_1848726BF:
		System.Byte ambientOcclusionQuality = settings.AmbientOcclusionQuality

		UnityEngine.Rendering.VolumeProfile profile2 = .profile

		System.Boolean boolean4 = profile2.TryGet<UnityEngine.Rendering.HighDefinition.AmbientOcclusion>(local7) //(T& component)

		if (boolean4 == False)
            goto INSN_184872756
        endif

		if (ambientOcclusionQuality == constant54)
            goto INSN_18487278A
        endif

		if (ambientOcclusionQuality == constant54)
            goto INSN_184872769
        endif

		if (ambientOcclusionQuality != constant55)
            goto INSN_184872756
        endif
		  = local7.
		ulong local23 = 0

		ambientOcclusionQuality.Override(local23) //(T x)

		INSN_184872756:
		return

		INSN_184872769:
		  = local7.

		INSN_18487278A:
		  = local7.
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetAntiAliasingModeForCamera(UnityEngine.Camera& camera, ProjectM.AntiAliasingMode newMode)
		System.Int32 local2 = newMode.value__

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean != False)
		else

		    UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData component = .GetComponent<UnityEngine.Rendering.HighDefinition.HDAdditionalCameraData>()
		endif
        
		ulong local9 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local9) //(Object x, Object y)

		if (boolean2 != False)
            goto INSN_184870D9B
        endif

		if (local2 == 0)
            goto INSN_184870DE3
        endif

		if (local2 == 0)
            goto INSN_184870DC7
        endif

		if (local2 == 0)
            goto INSN_184870DAB
        endif

		if (local2 != 1)
            goto INSN_184870D9B
        endif
		component.antialiasing = 3

		INSN_184870D9B:
		return

		INSN_184870DAB:
		. = 2
		return

		INSN_184870DC7:
		. = 1
		return

		INSN_184870DE3:
		. = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetAmbientOcclusionQuality(UnityEngine.Rendering.Volume& volume, ProjectM.QualitySetting newQuality)

		UnityEngine.Rendering.VolumeProfile profile = .profile

		System.Boolean boolean = profile.TryGet<UnityEngine.Rendering.HighDefinition.AmbientOcclusion>()

		if (boolean != False)

		    if (newQuality == constant11)
                goto INSN_184870C87
            endif

		    if (newQuality == constant11)
                goto INSN_184870C58
            endif

		    if (newQuality == constant12)
		          = local2.
		        ulong local6 = 0

		        newQuality.Override(local6) //(T x)
		    endif
            
		    return

		    INSN_184870C58:
		      = local2.
		    System.Int64 local7 = 1

		    profile.Override(local7) //(T x)
		    return

		    INSN_184870C87:
		      = local2.
		    System.Int64 local8 = 2

		    profile.Override(local8) //(T x)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetBloomQuality(UnityEngine.Rendering.Volume& volume, ProjectM.QualitySetting newQuality)

		UnityEngine.Rendering.VolumeProfile profile = .profile

		System.Boolean boolean = profile.TryGet<UnityEngine.Rendering.HighDefinition.Bloom>()

		if (boolean != False)

		    if (newQuality == constant11)
                goto INSN_184871147
            endif

		    if (newQuality == constant11)
                goto INSN_184871118
            endif

		    if (newQuality == constant12)
		          = local2.
		        ulong local6 = 0

		        newQuality.Override(local6) //(T x)
		    endif
            
		    return

		    INSN_184871118:
		      = local2.
		    System.Int64 local7 = 1

		    profile.Override(local7) //(T x)
		    return

		    INSN_184871147:
		      = local2.
		    System.Int64 local8 = 2

		    profile.Override(local8) //(T x)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Boolean ActiveTAA()
		ulong local0 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		System.Boolean local3 = graphicSettings.AntiAliasing == constant3
		return local3
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Single GetDynResForQualityMode(ProjectM.FSRQualityMode mode)

		if (mode != 0)

		    if (mode != 0)

		        if (mode != 0)

		            if (mode != 0)

		                if (mode == 1)
		                    return constant4
		                endif
                        
		                return constant5
		            endif
                    
		            return constant6
		        endif
                
		    endif
            
		    return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void TurnOffFSR(System.Single sharpness)
		ulong local2 = 0

		UnityEngine.Rendering.HighDefinition.HDRenderPipeline.SetFSRParameters(sharpness, local2) //(Single sharpness, Boolean useMipBias)
		ulong local3 = 0
		. = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		ulong local6 = 0
		graphicSettings.DynamicResolutionQuality = 1

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings2 = clientSettings2.GraphicSettings
		graphicSettings2.FsrQualityMode = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void TurnOnFSR(ProjectM.FSRQualityMode mode, System.Single sharpness)
		System.Int32 local2 = mode.value__
		System.Int64 local4 = 1

		UnityEngine.Rendering.HighDefinition.HDRenderPipeline.SetFSRParameters(sharpness, local4) //(Single sharpness, Boolean useMipBias)
		ulong local5 = 0
		. = 4

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings

		if (local2 != 0)

		    if (local2 != 0)

		        if (local2 != 0)

		            if (local2 != 0)

		                if (local2 == 1)
		                else
		                else
		                else
		                endif
                        
		                ulong local8 = 0
		                graphicSettings.DynamicResolutionQuality = constant26

		                ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		                ProjectM.GraphicsSettings graphicSettings2 = clientSettings2.GraphicSettings
		                graphicSettings2.FsrQualityMode = local2
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GraphicsSettingsManager
	static System.Void SetFSRQuality(ProjectM.FSRQualityMode mode)
		System.Int32 local1 = mode.value__
		ulong local2 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings = clientSettings.GraphicSettings
		System.Single fsrSharpness = graphicSettings.FsrSharpness
		ulong local6 = 0

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.GraphicsSettings graphicSettings2 = clientSettings2.GraphicSettings

		if (graphicSettings2.AntiAliasing == constant5)

		    if (local1 != 0)
		        System.Int64 local10 = 1

		        UnityEngine.Rendering.HighDefinition.HDRenderPipeline.SetFSRParameters(fsrSharpness, local10) //(Single sharpness, Boolean useMipBias)
		        ulong local11 = 0
		        . = 4

		        ProjectM.ClientSettings clientSettings3 = ProjectM.SettingsManager.ClientSettings
		        ProjectM.GraphicsSettings graphicSettings3 = clientSettings3.GraphicSettings

		        if (local1 != 0)

		            if (local1 != 0)

		                if (local1 != 0)

		                    if (local1 != 0)

		                        if (local1 == 1)
		                        else
		                        else
		                        else
		                        endif
                                
		                        ulong local14 = 0
		                        graphicSettings3.DynamicResolutionQuality = constant32

		                        ProjectM.ClientSettings clientSettings4 = ProjectM.SettingsManager.ClientSettings
		                        ProjectM.GraphicsSettings graphicSettings4 = clientSettings4.GraphicSettings
		                        graphicSettings4.FsrQualityMode = local1
		                        return
		                    endif
                            

		                    ProjectM.GraphicsSettingsManager.TurnOffFSR(fsrSharpness) //(Single sharpness)
		                    return
		                    throw new System.NullReferenceException()


