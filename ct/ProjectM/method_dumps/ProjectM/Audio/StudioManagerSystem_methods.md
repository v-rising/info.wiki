Type: StudioManagerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	Stunlock.Fmod.StudioManager get_StudioManager()
		Stunlock.Fmod.StudioManager StudioManager = this.<StudioManager>k__BackingField
		return StudioManager



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	System.Void set_StudioManager(Stunlock.Fmod.StudioManager value)
		this.<StudioManager>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	System.Void OnCreate()
		Stunlock.Fmod.StudioManager studioManager = new Stunlock.Fmod.StudioManager()

		studioManager..ctor()
		this.<StudioManager>k__BackingField = studioManager
		ulong local4 = 0

		System.Boolean boolean = Stunlock.Fmod.RuntimeUtils.VerifyPlatformLibsExist()
		ulong local6 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.SoundSettings sound = clientSettings.Sound
		Stunlock.Fmod.StudioManager StudioManager = this.<StudioManager>k__BackingField
		ulong local11 = 0

		Stunlock.Fmod.Settings instance = Stunlock.Fmod.Settings.Instance
		ulong local13 = 0

		ProjectM.ClientSettings clientSettings2 = ProjectM.SettingsManager.ClientSettings
		ProjectM.SoundSettings sound2 = clientSettings2.Sound
		System.Boolean local16 = sound2.Threaded == False

		FMOD.RESULT rESULT = StudioManager.Initialize(instance, null, local16) //(Settings fmodSettings, SPEAKERMODE speakerMode, Boolean synchronousUpdate)
		Stunlock.Fmod.StudioManager StudioManager2 = this.<StudioManager>k__BackingField

		StudioManager2.WaitForAllLoads()
		ulong local21 = 0

		Stunlock.Fmod.Settings instance2 = Stunlock.Fmod.Settings.Instance
		Stunlock.Fmod.StudioManager StudioManager3 = this.<StudioManager>k__BackingField
		Stunlock.Fmod.FMODPlatform FmodPlatform = StudioManager3.<FmodPlatform>k__BackingField

		System.Boolean isOverlayEnabled = instance2.IsOverlayEnabled(FmodPlatform) //(FMODPlatform platform)
		this._IsOverlayEnabled = isOverlayEnabled

		this.InitializeSettings()

		UnityEngine.Debug.LogException()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	System.Void InitSoftwareFormat()
		ulong local1 = 0

		ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		ProjectM.SoundSettings sound = clientSettings.Sound
		ulong local6 = 0

		Stunlock.Fmod.Settings instance = Stunlock.Fmod.Settings.Instance
		Stunlock.Fmod.StudioManager StudioManager = this.<StudioManager>k__BackingField
		Stunlock.Fmod.FMODPlatform FmodPlatform = StudioManager.<FmodPlatform>k__BackingField
		System.Int32 local11 = FmodPlatform.value__

		System.Int32 sampleRate = instance.GetSampleRate()

		if (sound.MonoSound != False)
		else
		    System.Int32 local14 = FmodPlatform.value__

		    System.Int32 speakerMode = instance.GetSpeakerMode()
		endif
        
		Stunlock.Fmod.StudioManager StudioManager2 = this.<StudioManager>k__BackingField
		FMOD.Studio.System studioSystem = StudioManager2.studioSystem

		FMOD.RESULT coreSystem = .getCoreSystem()

		if (coreSystem != 0)
            goto INSN_182C1FDD7
        endif

		FMOD.RESULT rESULT = .setSoftwareFormat()
		System.Int32 local22 = rESULT.value__

		if (rESULT == 0)
            goto INSN_182C1FDD7
        endif
		System.Object[] local23 = new System.Object[4]

		if (local23 == 0)
            goto INSN_182C1FC8D
        endif

		if (local23 == 0)
            goto INSN_182C1FDF7
        endif

		INSN_182C1FC8D:
		local23[0] = local23

		if (local23 == 0)
            goto INSN_182C1FCE1
        endif

		if (local23 == 0)
            goto INSN_182C1FE17
        endif

		INSN_182C1FCE1:
		local23[1] = local23

		if (local25 == 0)
            goto INSN_182C1FD33
        endif

		if (local25 == 0)
            goto INSN_182C1FE37
        endif

		INSN_182C1FD33:
		local23[2] = local25

		if (local25 == 0)
            goto INSN_182C1FD81
        endif

		if (local25 == 0)
            goto INSN_182C1FE57
        endif

		INSN_182C1FD81:
		local23[3] = local25

		System.String string = System.String.Format("[FMOD] Unable to setSoftwareFormat({0}, {1}, {2})! - {3}", local23) //(String format, Object[] args)

		UnityEngine.Debug.LogWarning(string) //(Object message)

		INSN_182C1FDD7:
		return
		throw new System.NullReferenceException()

		INSN_182C1FDF7:

		INSN_182C1FE17:

		INSN_182C1FE37:

		INSN_182C1FE57:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	System.Void InitializeSettings()
		ulong local1 = 0

		if (this._Initialized == local1)
		    ulong local2 = 0

		    ProjectM.ClientSettings clientSettings = ProjectM.SettingsManager.ClientSettings
		    ProjectM.SoundSettings sound = clientSettings.Sound
		    System.String driver = sound.Driver

		    System.Boolean boolean = System.Guid.TryParse()

		    if (boolean == False)
		        System.Guid empty = System.Guid.Empty
		    else
		    endif
            

		    System.Boolean boolean2 = this.SetDriver()
		    Stunlock.Fmod.StudioManager StudioManager = this.<StudioManager>k__BackingField
		    System.Guid masterBusGuid = ProjectM.Audio.FmodHelper.MasterBusGuid

		    FMOD.RESULT busByID = .getBusByID()

		    if (busByID != 0)
                goto INSN_182C20023
            endif
		    System.Boolean disableAllSounds = sound.DisableAllSounds

		    FMOD.RESULT rESULT = .setMute(disableAllSounds) //(Boolean mute)
		    System.Single masterVolume = sound.MasterVolume

		    FMOD.RESULT rESULT2 = .setVolume(masterVolume) //(Single volume)

		    INSN_182C20023:
		    Stunlock.Fmod.StudioManager StudioManager2 = this.<StudioManager>k__BackingField
		    System.Guid musicBusGuid = ProjectM.Audio.FmodHelper.MusicBusGuid

		    FMOD.RESULT busByID2 = .getBusByID()

		    if (busByID2 != 0)
                goto INSN_182C20097
            endif
		    System.Boolean disableMusic = sound.DisableMusic

		    FMOD.RESULT rESULT3 = .setMute(disableMusic) //(Boolean mute)

		    INSN_182C20097:
		    Stunlock.Fmod.StudioManager StudioManager3 = this.<StudioManager>k__BackingField
		    System.Guid ambienceGuid = ProjectM.Audio.FmodHelper.AmbienceGuid

		    FMOD.RESULT vCAByID = .getVCAByID()

		    if (vCAByID != 0)
                goto INSN_182C2010C
            endif
		    System.Single ambienceVolume = sound.AmbienceVolume

		    FMOD.RESULT rESULT4 = .setVolume(ambienceVolume) //(Single volume)

		    INSN_182C2010C:
		    Stunlock.Fmod.StudioManager StudioManager4 = this.<StudioManager>k__BackingField
		    System.Guid musicGuid = ProjectM.Audio.FmodHelper.MusicGuid

		    FMOD.RESULT vCAByID2 = .getVCAByID()

		    if (vCAByID2 != 0)
                goto INSN_182C20181
            endif
		    System.Single musicVolume = sound.MusicVolume

		    FMOD.RESULT rESULT5 = .setVolume(musicVolume) //(Single volume)

		    INSN_182C20181:
		    Stunlock.Fmod.StudioManager StudioManager5 = this.<StudioManager>k__BackingField
		    System.Guid soundEffectsGuid = ProjectM.Audio.FmodHelper.SoundEffectsGuid

		    FMOD.RESULT vCAByID3 = .getVCAByID()

		    if (vCAByID3 != 0)
                goto INSN_182C201F6
            endif
		    System.Single soundEffectsVolume = sound.SoundEffectsVolume

		    FMOD.RESULT rESULT6 = .setVolume(soundEffectsVolume) //(Single volume)

		    INSN_182C201F6:
		    Stunlock.Fmod.StudioManager StudioManager6 = this.<StudioManager>k__BackingField
		    System.Guid voiceOverGuid = ProjectM.Audio.FmodHelper.VoiceOverGuid

		    FMOD.RESULT vCAByID4 = .getVCAByID()

		    if (vCAByID4 != 0)
                goto INSN_182C2026B
            endif
		    System.Single voiceOverVolume = sound.VoiceOverVolume

		    FMOD.RESULT rESULT7 = .setVolume(voiceOverVolume) //(Single volume)

		    INSN_182C2026B:
		    Stunlock.Fmod.StudioManager StudioManager7 = this.<StudioManager>k__BackingField
		    System.Guid uIEffectsGuid = ProjectM.Audio.FmodHelper.UIEffectsGuid

		    FMOD.RESULT vCAByID5 = .getVCAByID()

		    if (vCAByID5 != 0)
                goto INSN_182C202DC
            endif
		    System.Single uIVolume = sound.UIVolume

		    FMOD.RESULT rESULT8 = .setVolume(uIVolume) //(Single volume)

		    INSN_182C202DC:
		    this._Initialized = True
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	System.Boolean SetDriver(System.Guid setDriverGuid)
		ulong local2 = 0
		Stunlock.Fmod.StudioManager StudioManager = this.<StudioManager>k__BackingField

		FMOD.RESULT coreSystem = .getCoreSystem()

		if (coreSystem == 0)

		    FMOD.RESULT numDrivers = .getNumDrivers()

		    if (numDrivers == 0)
		        System.Guid empty = System.Guid.Empty

		        System.Boolean boolean = System.Guid.op_Equality()

		        if (boolean == False)

		            FMOD.RESULT driverInfo = .getDriverInfo()

		            if (driverInfo == 0)

		                System.Boolean boolean2 = System.Guid.op_Inequality()

		                if (boolean2 == False)
                            goto INSN_182C20940
                        endif
		            endif
                    
		            local2 += 1

		            INSN_182C20940:

		            FMOD.RESULT rESULT = .setDriver(local2) //(Int32 driver)

		            if (rESULT != 0)
                        goto INSN_182C209DB
                    endif
		            return True
		        endif
                

		        UnityEngine.Debug.Log("Setting sound card to default.") //(Object message)
		        ulong local20 = 0

		        FMOD.RESULT rESULT2 = .setDriver(local20) //(Int32 driver)

		        if (rESULT2 == 0)
                    goto INSN_182C20956
                endif

		        UnityEngine.Debug.Log("Unable to set the default sound driver.") //(Object message)
		    endif
            
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	System.Void OnDestroy()
		Stunlock.Fmod.StudioManager StudioManager = this.<StudioManager>k__BackingField

		StudioManager.Destroy()
		this.<StudioManager>k__BackingField = 0
		Stunlock.Fmod.FmodDebugOverlayMonoBehaviour _DebugOverlay = this._DebugOverlay
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(_DebugOverlay, local6) //(Object x, Object y)

		if (boolean != False)
		    Stunlock.Fmod.FmodDebugOverlayMonoBehaviour _DebugOverlay2 = this._DebugOverlay

		    UnityEngine.GameObject gameObject = _DebugOverlay2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	System.Void OnUpdate()

		this.InitializeSettings()
		Stunlock.Fmod.FmodDebugOverlayMonoBehaviour _DebugOverlay = this._DebugOverlay

		if (this._IsOverlayEnabled == False)
		    ulong local4 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Inequality(_DebugOverlay, local4) //(Object x, Object y)

		    if (boolean == False)
                goto INSN_182C2074F
            endif
		    Stunlock.Fmod.FmodDebugOverlayMonoBehaviour _DebugOverlay2 = this._DebugOverlay

		    UnityEngine.GameObject gameObject = _DebugOverlay2.gameObject

		    UnityEngine.Object.Destroy(gameObject) //(Object obj)
		else
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(_DebugOverlay, local11) //(Object x, Object y)

		    if (boolean2 != False)
		        UnityEngine.GameObject gameObject2 = new UnityEngine.GameObject()

		        gameObject2..ctor("FmodDebugOverlay") //(String name)

		        UnityEngine.Object.DontDestroyOnLoad(gameObject2) //(Object target)

		        Stunlock.Fmod.FmodDebugOverlayMonoBehaviour fmodDebugOverlayMonoBehaviour = gameObject2.AddComponent<Stunlock.Fmod.FmodDebugOverlayMonoBehaviour>()
		        this._DebugOverlay = fmodDebugOverlayMonoBehaviour
		        Stunlock.Fmod.FmodDebugOverlayMonoBehaviour _DebugOverlay3 = this._DebugOverlay
		        Stunlock.Fmod.StudioManager StudioManager = this.<StudioManager>k__BackingField
		        _DebugOverlay3.StudioManager = StudioManager
		    endif
            
		    Stunlock.Fmod.StudioManager StudioManager2 = this.<StudioManager>k__BackingField

		    StudioManager2.Update()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	System.String GetPrintableSoundState()
		ulong local2 = 0
		Stunlock.Fmod.StudioManager StudioManager = this.<StudioManager>k__BackingField

		FMOD.RESULT cPUUsage = local2.getCPUUsage()

		FMOD.RESULT numListeners = local2.getNumListeners()

		FMOD.RESULT bufferUsage = local2.getBufferUsage()

		[instruction error - managed method being called is null]
		Stunlock.Fmod.StudioManager StudioManager2 = this.<StudioManager>k__BackingField

		FMOD.RESULT channelsPlaying = local2.getChannelsPlaying()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine("Printing sound info:") //(String value)
		System.Object[] local20 = new System.Object[4]

		if (local20 != 0)

		    if (local20 == 0)
                goto INSN_182C1FA40
            endif
		endif
        
		local20[0] = local20

		if (local20 == 0)
            goto INSN_182C1F7EB
        endif

		if (local20 == 0)
            goto INSN_182C1FA60
        endif

		INSN_182C1F7EB:
		local20[1] = local20

		if (local20 == 0)
            goto INSN_182C1F83E
        endif

		if (local20 == 0)
            goto INSN_182C1FA80
        endif

		INSN_182C1F83E:
		local20[2] = local20

		if (local20 == 0)
            goto INSN_182C1F891
        endif

		if (local20 == 0)
            goto INSN_182C1FAA0
        endif

		INSN_182C1F891:
		local20[3] = local20

		System.String string = System.String.Format("cpu usage: DSP = {0} studio = {1} stream = {2} update = {3}", local20) //(String format, Object[] args)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string) //(String value)

		System.String string2 = System.String.Format("memory usage: currentAlloc = {0} MB maxAlloc = {1} MB", stringBuilder3, stringBuilder3) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string2) //(String value)

		System.String string3 = System.String.Format("num listeners: {0}", stringBuilder4) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string3) //(String value)

		System.String string4 = System.String.Format("channels: real = {0}, total = {1}", stringBuilder5, stringBuilder5) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string4) //(String value)

		System.String string5 = System.String.Format("bufferUsage: current usage = {0} peak usage = {1}", stringBuilder6, stringBuilder6) //(String format, Object arg0, Object arg1)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string5) //(String value)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine("") //(String value)

		System.String string6 = stringBuilder.ToString()
		return string6
		throw new System.NullReferenceException()

		INSN_182C1FA40:

		INSN_182C1FA60:

		INSN_182C1FA80:

		INSN_182C1FAA0:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	System.Void .ctor()
		this.PlayMusic = True

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StudioManagerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


