Type: Settings


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	static Stunlock.Fmod.Settings get_Instance()
		Stunlock.Fmod.Settings instance = Stunlock.Fmod.Settings.instance
		ulong local2 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(instance, local2) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Object object = UnityEngine.Resources.Load("FMODStudioSettings") //(String path)

		    if (object == 0)
		    else
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local7 = 0
		    endif
            
		    Stunlock.Fmod.Settings.instance = object
		    Stunlock.Fmod.Settings instance2 = Stunlock.Fmod.Settings.instance
		    ulong local11 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(instance2, local11) //(Object x, Object y)

		    if (boolean2 == False)
                goto INSN_1815DFC3F
            endif

		    UnityEngine.Debug.Log("[FMOD] Cannot find integration settings, creating default settings") //(Object message)

		    Stunlock.Fmod.Settings settings = UnityEngine.ScriptableObject.CreateInstance<Stunlock.Fmod.Settings>()
		    Stunlock.Fmod.Settings.instance = settings
		    Stunlock.Fmod.Settings instance3 = Stunlock.Fmod.Settings.instance

		    instance3.name = "FMOD Studio Integration Settings"
		endif
        
		Stunlock.Fmod.Settings instance4 = Stunlock.Fmod.Settings.instance
		return instance4
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.String get_SourceProjectPath()
		System.String sourceProjectPath = this.sourceProjectPath
		return sourceProjectPath



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.Void set_SourceProjectPath(System.String value)
		this.sourceProjectPath = value



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.String get_SourceBankPath()
		System.String sourceBankPath = this.sourceBankPath
		return sourceBankPath



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.Void set_SourceBankPath(System.String value)
		this.sourceBankPath = value



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	static Stunlock.Fmod.FMODPlatform GetParent(Stunlock.Fmod.FMODPlatform platform)

		if (platform <= 21)
		    System.Int32 local1 = platform.value__
		    platform += constant2
		    System.Int64 local2 = 2
		    return local2
		    System.Int64 local3 = 4
		    return local3
		    System.Int64 local4 = 3
		    return local4
		    System.Int64 local5 = 7
		    return local5
		endif
        
		ulong local6 = 0
		return local6
		local6 += 4
		local6 += 0
		local6 += 204



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	static System.Boolean HasSetting(System.Collections.Generic.List`1<T> list, Stunlock.Fmod.FMODPlatform platform)
		System.Int32 local2 = platform.value__

		if ( == 1)
		endif
        
		  = new ()
		  = list.
		System.Int32 _size = list._size

		if ( != 1)
            goto INSN_18200AB47
        endif

		INSN_18200AB47:
		  = new ()
		  = _size.

		System.Collections.Generic.IEnumerator`1<T> enumerator = list.GetEnumerator()
		return enumerator
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	static U GetSetting(System.Collections.Generic.List`1<T> list, Stunlock.Fmod.FMODPlatform platform, U def)
		System.Int32 local3 = platform.value__

		if ( == 1)
		endif
        
		Stunlock.Fmod.Settings settings = new Stunlock.Fmod.Settings()
		settings.m_CachedPtr = local3

		if ( != 1)
            goto INSN_18200A87A
        endif

		INSN_18200A87A:
		  = new ()
		  = .
		  = .

		if (settings == 0)
            goto INSN_18200A8DD
        endif
		System.Boolean switchSettingsMigration = settings.SwitchSettingsMigration
		return switchSettingsMigration

		INSN_18200A8DD:

		Stunlock.Fmod.FMODPlatform parent = Stunlock.Fmod.Settings.GetParent()
		System.Int32 local10 = parent.value__

		if (parent != 0)
            goto INSN_18200A911
        endif

		INSN_18200A911:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	static System.Void SetSetting(System.Collections.Generic.List`1<T> list, Stunlock.Fmod.FMODPlatform platform, U value)
		System.Int32 local3 = platform.value__

		if ( == 1)
		endif
        
		  = new ()
		  = list.
		System.Int32 _size = list._size

		if ( != 1)
            goto INSN_18200AD0E
        endif

		INSN_18200AD0E:
		  = new ()
		  = .
		  = .
		  = _size.

		if ( != 0)
            goto INSN_18200AD81
        endif
		_size. = 

		INSN_18200AD81:
		_size. = value
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	static System.Void RemoveSetting(System.Collections.Generic.List`1<T> list, Stunlock.Fmod.FMODPlatform platform)
		System.Int32 local2 = platform.value__

		if ( == 1)
		endif
        
		  = new ()
		  = list.
		System.Int32 _size = list._size

		if ( != 1)
            goto INSN_18200AC29
        endif

		INSN_18200AC29:
		  = new ()
		  = _size.

		System.Collections.Generic.IEnumerator`1<T> enumerator = list.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.Boolean IsLiveUpdateEnabled(Stunlock.Fmod.FMODPlatform platform)
		System.Int32 local2 = platform.value__
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> liveUpdateSettings = this.LiveUpdateSettings

		Stunlock.Fmod.PlatformBoolSetting setting = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>()
		System.Boolean local6 = setting == 1
		return local6



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.Boolean IsOverlayEnabled(Stunlock.Fmod.FMODPlatform platform)
		System.Int32 local2 = platform.value__
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> overlaySettings = this.OverlaySettings

		Stunlock.Fmod.PlatformBoolSetting setting = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>()
		System.Boolean local6 = setting == 1
		return local6



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.Int32 GetRealChannels(Stunlock.Fmod.FMODPlatform platform)
		System.Int32 local2 = platform.value__
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> realChannelSettings = this.RealChannelSettings

		Stunlock.Fmod.PlatformIntSetting setting = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()
		return setting



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.Int32 GetVirtualChannels(Stunlock.Fmod.FMODPlatform platform)
		System.Int32 local2 = platform.value__
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> virtualChannelSettings = this.VirtualChannelSettings

		Stunlock.Fmod.PlatformIntSetting setting = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()
		return setting



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.Int32 GetSpeakerMode(Stunlock.Fmod.FMODPlatform platform)
		System.Int32 local2 = platform.value__
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> speakerModeSettings = this.SpeakerModeSettings

		Stunlock.Fmod.PlatformIntSetting setting = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()
		return setting



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.Int32 GetSampleRate(Stunlock.Fmod.FMODPlatform platform)
		System.Int32 local2 = platform.value__
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> sampleRateSettings = this.SampleRateSettings

		Stunlock.Fmod.PlatformIntSetting setting = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()
		return setting



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.String GetBankPlatform(Stunlock.Fmod.FMODPlatform platform)
		System.Int32 local2 = platform.value__

		if (this.HasPlatforms != False)
		    System.Collections.Generic.List`1<Stunlock.Fmod.PlatformStringSetting> bankDirectorySettings = this.BankDirectorySettings

		    Stunlock.Fmod.PlatformStringSetting setting = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformStringSetting, System.String>()
		    return setting
		endif
        
		return ""



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.Void .ctor()
		this.HasSourceProject = True
		this.TargetAssetPath = "FMODBanks"
		this.LoggingLevel = 2
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor()
		this.Plugins = list
		this.LiveUpdatePort = 0x2430

		base..ctor()
		System.Collections.Generic.List`1<System.String> list2 = new System.Collections.Generic.List`1<System.String>()

		list2..ctor()
		this.MasterBanks = list2
		System.Collections.Generic.List`1<System.String> list3 = new System.Collections.Generic.List`1<System.String>()

		list3..ctor()
		this.Banks = list3
		System.Collections.Generic.List`1<System.String> list4 = new System.Collections.Generic.List`1<System.String>()

		list4..ctor()
		this.BanksToLoad = list4
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> list5 = new System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting>()

		list5..ctor()
		this.RealChannelSettings = list5
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> list6 = new System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting>()

		list6..ctor()
		this.VirtualChannelSettings = list6
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> list7 = new System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting>()

		list7..ctor()
		this.LoggingSettings = list7
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> list8 = new System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting>()

		list8..ctor()
		this.LiveUpdateSettings = list8
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> list9 = new System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting>()

		list9..ctor()
		this.OverlaySettings = list9
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> list10 = new System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting>()

		list10..ctor()
		this.SampleRateSettings = list10
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> list11 = new System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting>()

		list11..ctor()
		this.SpeakerModeSettings = list11
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformStringSetting> list12 = new System.Collections.Generic.List`1<Stunlock.Fmod.PlatformStringSetting>()

		list12..ctor()
		this.BankDirectorySettings = list12
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> loggingSettings = this.LoggingSettings

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>()
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> liveUpdateSettings = this.LiveUpdateSettings

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>()
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> overlaySettings = this.OverlaySettings

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>()
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> sampleRateSettings = this.SampleRateSettings

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> realChannelSettings = this.RealChannelSettings

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> virtualChannelSettings = this.VirtualChannelSettings

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()
		ulong local20 = 0
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> loggingSettings2 = this.LoggingSettings
		System.Int32 2 = 2

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>(loggingSettings2, 2, local20) //(List`1 list, FMODPlatform platform, U value)
		ulong local22 = 0
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> liveUpdateSettings2 = this.LiveUpdateSettings
		System.Int32 2 = 2

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>(liveUpdateSettings2, 2, local22) //(List`1 list, FMODPlatform platform, U value)
		ulong local24 = 0
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> overlaySettings2 = this.OverlaySettings
		System.Int32 2 = 2

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>(overlaySettings2, 2, local24) //(List`1 list, FMODPlatform platform, U value)
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> realChannelSettings2 = this.RealChannelSettings

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(realChannelSettings2, 2, local24) //(List`1 list, FMODPlatform platform, U value)
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> virtualChannelSettings2 = this.VirtualChannelSettings

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(virtualChannelSettings2, 2, local24) //(List`1 list, FMODPlatform platform, U value)
		ulong local28 = 0
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> sampleRateSettings2 = this.SampleRateSettings
		System.Int32 2 = 2

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(sampleRateSettings2, 2, local28) //(List`1 list, FMODPlatform platform, U value)
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> speakerModeSettings = this.SpeakerModeSettings

		Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(speakerModeSettings, 2, local28) //(List`1 list, FMODPlatform platform, U value)
		this.ImportType = 0
		this.AutomaticEventLoading = True
		this.AutomaticSampleLoading = False
		this.EnableMemoryTracking = False
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	System.Void OnEnable()

		if (this.SwitchSettingsMigration == False)
		    System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> loggingSettings = this.LoggingSettings
		    ulong local2 = 0
		    System.Int32 4 = 4

		    Stunlock.Fmod.PlatformBoolSetting setting = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>(loggingSettings, 4, local2) //(List`1 list, FMODPlatform platform, U def)

		    Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>(loggingSettings, 20, setting) //(List`1 list, FMODPlatform platform, U value)
		    System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> liveUpdateSettings = this.LiveUpdateSettings
		    ulong local5 = 0
		    System.Int32 4 = 4

		    Stunlock.Fmod.PlatformBoolSetting setting2 = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>(liveUpdateSettings, 4, local5) //(List`1 list, FMODPlatform platform, U def)

		    Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>(liveUpdateSettings, 20, setting2) //(List`1 list, FMODPlatform platform, U value)
		    System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> overlaySettings = this.OverlaySettings
		    ulong local8 = 0
		    System.Int32 4 = 4

		    Stunlock.Fmod.PlatformBoolSetting setting3 = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>(overlaySettings, 4, local8) //(List`1 list, FMODPlatform platform, U def)

		    Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>(overlaySettings, 20, setting3) //(List`1 list, FMODPlatform platform, U value)
		    System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> realChannelSettings = this.RealChannelSettings

		    Stunlock.Fmod.PlatformIntSetting setting4 = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()

		    Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(realChannelSettings, 20, setting4) //(List`1 list, FMODPlatform platform, U value)
		    System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> virtualChannelSettings = this.VirtualChannelSettings

		    Stunlock.Fmod.PlatformIntSetting setting5 = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(virtualChannelSettings, 4, setting4) //(List`1 list, FMODPlatform platform, U def)

		    Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(virtualChannelSettings, 20, setting5) //(List`1 list, FMODPlatform platform, U value)
		    System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> sampleRateSettings = this.SampleRateSettings
		    ulong local15 = 0
		    System.Int32 4 = 4

		    Stunlock.Fmod.PlatformIntSetting setting6 = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(sampleRateSettings, 4, local15) //(List`1 list, FMODPlatform platform, U def)

		    Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(sampleRateSettings, 20, setting6) //(List`1 list, FMODPlatform platform, U value)
		    System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> speakerModeSettings = this.SpeakerModeSettings

		    Stunlock.Fmod.PlatformIntSetting setting7 = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(speakerModeSettings, 4, setting6) //(List`1 list, FMODPlatform platform, U def)

		    Stunlock.Fmod.Settings.SetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>(speakerModeSettings, 20, setting7) //(List`1 list, FMODPlatform platform, U value)
		    this.SwitchSettingsMigration = True
		endif
        
		System.String sourceProjectPath = this.sourceProjectPath

		System.Boolean isNullOrEmpty = System.String.IsNullOrEmpty(sourceProjectPath) //(String value)

		if (isNullOrEmpty != False)
            goto INSN_1815DF4B1
        endif

		System.String string = sourceProjectPath.Replace({'92' (constant value of type System.Char)}, null) //(Char oldChar, Char newChar)

		INSN_1815DF4B1:
		this.sourceProjectPath = string
		System.String sourceBankPathUnformatted = this.SourceBankPathUnformatted

		System.Boolean isNullOrEmpty2 = System.String.IsNullOrEmpty(sourceBankPathUnformatted) //(String value)

		if (isNullOrEmpty2 != False)
            goto INSN_1815DF4EF
        endif

		System.String string2 = sourceBankPathUnformatted.Replace({'92' (constant value of type System.Char)}, null) //(Char oldChar, Char newChar)

		INSN_1815DF4EF:
		this.SourceBankPathUnformatted = string2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.Settings
	static System.Void .cctor()


