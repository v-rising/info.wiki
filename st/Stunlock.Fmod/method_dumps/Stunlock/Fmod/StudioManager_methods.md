Type: StudioManager


	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	FMOD.Studio.System get_StudioSystem()
		FMOD.Studio.System studioSystem = this.studioSystem
		return studioSystem



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	FMOD.System get_CoreSystem()
		FMOD.System coreSystem = this.coreSystem
		return coreSystem



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	Stunlock.Fmod.FMODPlatform get_FmodPlatform()
		Stunlock.Fmod.FMODPlatform FmodPlatform = this.<FmodPlatform>k__BackingField
		return FmodPlatform



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void set_FmodPlatform(Stunlock.Fmod.FMODPlatform value)
		this.<FmodPlatform>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	static FMOD.RESULT DEBUG_CALLBACK(FMOD.DEBUG_FLAGS flags, System.IntPtr filePtr, System.Int32 line, System.IntPtr funcPtr, System.IntPtr messagePtr)
		System.UInt32 local5 = flags.value__

		if (local5 != 1)

		    if (local5 != 2)

		        if (local5 == 4)

		            System.String string = FMOD.StringWrapper.op_Implicit()

		            System.String string2 = FMOD.StringWrapper.op_Implicit()

		            System.String string3 = System.String.Format("[FMOD] {0} : {1}", string, string2) //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.Log(string3) //(Object message)
		            ulong local13 = 0
		            return local13
		        endif
                

		        System.String string4 = FMOD.StringWrapper.op_Implicit()

		        System.String string5 = FMOD.StringWrapper.op_Implicit()

		        System.String string6 = System.String.Format("[FMOD] {0} : {1}", string4, string5) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogWarning(string6) //(Object message)
		        ulong local21 = 0
		        return local21
		    endif
            

		    System.String string7 = FMOD.StringWrapper.op_Implicit()

		    System.String string8 = FMOD.StringWrapper.op_Implicit()

		    System.String string9 = System.String.Format("[FMOD] {0} : {1}", string7, string8) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.LogError(string9) //(Object message)
		endif
        
		ulong local29 = 0
		return local29



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	FMOD.RESULT Initialize(Stunlock.Fmod.Settings fmodSettings, FMOD.SPEAKERMODE speakerMode, System.Boolean synchronousUpdate)
		System.Int32 96 = 96
		ulong local5 = 0
		ulong local6 = 0
		this.<FmodPlatform>k__BackingField = 8
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> sampleRateSettings = fmodSettings.SampleRateSettings

		Stunlock.Fmod.PlatformIntSetting setting = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()
		Stunlock.Fmod.FMODPlatform FmodPlatform = this.<FmodPlatform>k__BackingField
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> realChannelSettings = fmodSettings.RealChannelSettings
		System.Int32 local11 = FmodPlatform.value__

		Stunlock.Fmod.PlatformIntSetting setting2 = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()

		System.Int32 int32 = System.Math.Min()
		Stunlock.Fmod.FMODPlatform FmodPlatform2 = this.<FmodPlatform>k__BackingField
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformIntSetting> virtualChannelSettings = fmodSettings.VirtualChannelSettings
		System.Int32 local17 = FmodPlatform2.value__

		Stunlock.Fmod.PlatformIntSetting setting3 = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformIntSetting, System.Int32>()
		ulong local19 = 0

		System.DateTime now = System.DateTime.Now

		[instruction error - managed method being called is null]
		Stunlock.Fmod.FMODPlatform FmodPlatform3 = this.<FmodPlatform>k__BackingField
		System.Collections.Generic.List`1<Stunlock.Fmod.PlatformBoolSetting> liveUpdateSettings = fmodSettings.LiveUpdateSettings
		System.Int32 local25 = FmodPlatform3.value__

		Stunlock.Fmod.PlatformBoolSetting setting4 = Stunlock.Fmod.Settings.GetSetting<Stunlock.Fmod.PlatformBoolSetting, Stunlock.Fmod.TriStateBool>()

		if (setting4 == 1)
		endif
        

		FMOD.RESULT rESULT = FMOD.Studio.System.create()
		System.Int32 local31 = rESULT.value__

		this.CheckInitResult()
		FMOD.Studio.System studioSystem = this.studioSystem

		[instruction error - managed method being called is null]
		Stunlock.Fmod.StudioManager.cachedStudioSystemHandle = rESULT

		FMOD.RESULT coreSystem = .getCoreSystem()
		System.Int32 local37 = coreSystem.value__

		this.CheckInitResult()

		this.CheckInitResult()

		this.CheckInitResult()

		this.CheckInitResult()

		FMOD.RESULT rESULT2 = .setAdvancedSettings()
		System.Int32 local48 = rESULT2.value__

		this.CheckInitResult()
		ulong local49 = 0

		Stunlock.Fmod.Settings instance = Stunlock.Fmod.Settings.Instance
		System.String encryptionKey = instance.EncryptionKey
		ulong local52 = 0

		[instruction error - managed method being called is null]

		if (instance != 0)
            goto INSN_1815E696C
        endif
		ulong local53 = 0
		ulong local54 = 0

		Stunlock.Fmod.Settings instance2 = Stunlock.Fmod.Settings.Instance
		System.String encryptionKey2 = instance2.EncryptionKey

		FMOD.RESULT rESULT3 = .setAdvancedSettings(local52, encryptionKey2) //(ADVANCEDSETTINGS settings, String encryptionKey)
		System.Int32 local60 = rESULT3.value__

		this.CheckInitResult()

		INSN_1815E696C:
		ulong local61 = 0

		Stunlock.Fmod.Settings instance3 = Stunlock.Fmod.Settings.Instance
		ulong local63 = 0

		FMOD.RESULT rESULT4 = .initialize()

		if (rESULT4 == 0)
            goto INSN_1815E6AD0
        endif

		if (local6 != 0)
            goto INSN_1815E6AD0
        endif
		System.Int32 1 = 1
		System.Object[] local66 = new System.Object[0]

		System.String string = local66.ToString()
		local68 = local66

		if (string == 0)
            goto INSN_1815E6A7D
        endif

		if (constant128 == 0)
            goto INSN_1815E6BBB
        endif

		INSN_1815E6A7D:
		local66[0] = string

		UnityEngine.Debug.LogErrorFormat("[FMOD] Studio::System::initialize returned {0}, defaulting to no-sound mode.", local66) //(String format, Object[] args)

		INSN_1815E6AD0:

		this.CheckInitResult()

		if (8 == 1)
            goto INSN_1815E6B64
        endif

		FMOD.RESULT rESULT5 = .flushCommands()

		FMOD.RESULT rESULT6 = .update()

		if (rESULT6 != 43)
            goto INSN_1815E6B64
        endif

		UnityEngine.Debug.LogWarning("[FMOD] Cannot open network port for Live Update (in-use), restarting with Live Update disabled.") //(Object message)

		FMOD.RESULT rESULT7 = .release()
		System.Int32 local79 = rESULT7.value__

		this.CheckInitResult()

		INSN_1815E6B64:

		this.LoadPlugins(fmodSettings) //(Settings fmodSettings)

		this.LoadBanks(fmodSettings) //(Settings fmodSettings)

		this.AddAudioRecordingDSP()
		System.Int32 local83 = rESULT4.value__
		return local83
		throw new System.NullReferenceException()

		INSN_1815E6BBB:



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void LoadBanks(Stunlock.Fmod.Settings fmodSettings)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		if (fmodSettings.ImportType == local2)
		    Stunlock.Fmod.BankLoadType bankLoadType = fmodSettings.BankLoadType

		    if (bankLoadType != 0)

		        if (bankLoadType == 1)
		            System.Collections.Generic.List`1<System.String> banksToLoad = fmodSettings.BanksToLoad

		            System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		            System.Boolean boolean = .MoveNext()

		            if (boolean != False)

		                [instruction error - managed method being called is null]

		                if (boolean == False)
		                    System.Boolean automaticSampleLoading = fmodSettings.AutomaticSampleLoading

		                    this.LoadBank(local2, automaticSampleLoading) //(String bankName, Boolean loadSamples)
		                endif
                        

		                .Dispose()

		                if (constant21 != 0)
                            goto INSN_1815E7224
                        endif

		                FMOD.RESULT rESULT = .flushSampleLoading()
		            else
		                System.Collections.Generic.List`1<System.String> masterBanks = fmodSettings.MasterBanks

		                System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		                System.Boolean boolean2 = .MoveNext()

		                if (boolean2 != False)

		                    System.String string = System.String.Concat(local2, ".strings") //(String str0, String str1)
		                    System.Boolean automaticSampleLoading2 = fmodSettings.AutomaticSampleLoading

		                    this.LoadBank(string, automaticSampleLoading2) //(String bankName, Boolean loadSamples)
		                    System.Boolean automaticSampleLoading3 = fmodSettings.AutomaticSampleLoading

		                    this.LoadBank(local2, automaticSampleLoading3) //(String bankName, Boolean loadSamples)
		                endif
                        
		                local3 += 1

		                .Dispose()

		                if (constant35 != 0)
                            goto INSN_1815E7231
                        endif

		                if (local3 == 0)
                            goto INSN_1815E70F7
                        endif
		                System.Int32 -1 = 4294967295

		                INSN_1815E70F7:

		                System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()

		                System.Boolean boolean3 = .MoveNext()

		                if (boolean3 == False)
                            goto INSN_1815E716C
                        endif

		                .LoadBank()

		                INSN_1815E716C:

		                .Dispose()

		                if (constant51 != 0)
                            goto INSN_1815E723B
                        endif

		                FMOD.RESULT rESULT2 = .flushSampleLoading()
		            endif
                    

		            UnityEngine.Debug.LogException(local3) //(Exception exception)
		        endif
                
		        return
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_1815E7224:
		        throw new System.NullReferenceException()

		        INSN_1815E7231:

		        INSN_1815E723B:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void WaitForAllLoads()

		FMOD.RESULT rESULT = .flushSampleLoading()
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void LoadBank(System.String bankName, System.Boolean loadSamples)
		System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank> loadedBanks = this.loadedBanks
		ulong local4 = 0
		throw new System.NullReferenceException()

		if (local5 == 0)
		    ulong local6 = 0

		    System.String streamingAssetsPath = UnityEngine.Application.streamingAssetsPath

		    System.String extension = System.IO.Path.GetExtension(bankName) //(String path)

		    System.Boolean boolean = System.String.op_Inequality(extension, ".bank") //(String a, String b)

		    if (boolean != False)
		    endif
            

		    System.String string = System.String.Format("{0}/{1}", streamingAssetsPath, bankName) //(String format, Object arg0, Object arg1)
		    ulong local15 = 0

		    FMOD.RESULT rESULT = .loadBankFile(string, local15, local4) //(String filename, LOAD_BANK_FLAGS flags, Bank& bank)
		    System.Int32 local17 = rESULT.value__

		    if (local17 == 0)
                goto INSN_1815E6D6B
            endif

		    if (local17 != 70)
                goto INSN_1815E6E43
            endif

		    INSN_1815E6D6B:

		    if (loadSamples == False)
                goto INSN_1815E6D84
            endif

		    FMOD.RESULT rESULT2 = .loadSampleData()

		    INSN_1815E6D84:
		    System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank> loadedBanks2 = this.loadedBanks

		    loadedBanks2.Add(bankName, local4) //(TKey key, TValue value)
		    return
		endif
        
		System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank> loadedBanks3 = this.loadedBanks

		TValue item = .Item
		item += 1

		if (loadSamples == False)
            goto INSN_1815E6E10
        endif

		FMOD.RESULT rESULT3 = .loadSampleData()

		INSN_1815E6E10:
		System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank> loadedBanks4 = this.loadedBanks

		loadedBanks4.set_Item()
		throw new System.NullReferenceException()

		INSN_1815E6E43:
		Stunlock.Fmod.BankLoadException bankLoadException = new Stunlock.Fmod.BankLoadException()

		bankLoadException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void LoadedBankRegister(Stunlock.Fmod.StudioManager/LoadedBank loadedBank, System.String bankPath, System.String bankName, System.Boolean loadSamples, FMOD.RESULT loadResult)

		if ( != 0)

		    if ( == 70)
		        loadedBank.RefCount = 2
		        System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank> loadedBanks = this.loadedBanks

		        loadedBanks.Add()
		        return
		    endif
            
		    loadedBank.RefCount = 1

		    if ( != 0)

		        FMOD.RESULT rESULT = loadedBank.loadSampleData()
		        throw new System.NullReferenceException()
		    endif
            
		    Stunlock.Fmod.BankLoadException bankLoadException = new Stunlock.Fmod.BankLoadException()

		    bankLoadException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void UnloadBank(System.String bankName)
		System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank> loadedBanks = this.loadedBanks
		ulong local3 = 0

		System.Boolean boolean = loadedBanks.TryGetValue(bankName, local3) //(TKey key, TValue& value)

		if (boolean != False)

		    if (boolean == False)
                goto INSN_1815E7A8F
            endif
		    System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank> loadedBanks2 = this.loadedBanks

		    loadedBanks2.set_Item(bankName, local3) //(TKey key, TValue value)
		endif
        
		return

		INSN_1815E7A8F:

		FMOD.RESULT rESULT = .unload()

		System.Boolean boolean2 = .Remove(bankName) //(TKey key)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void LoadPlugins(Stunlock.Fmod.Settings fmodSettings)
		ulong local3 = 0
		ulong local4 = 0
		System.Collections.Generic.List`1<System.String> plugins = fmodSettings.Plugins

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    [instruction error - managed method being called is null]

		    if (boolean == False)

		        System.String pluginPath = Stunlock.Fmod.RuntimeUtils.GetPluginPath(local3) //(String pluginName)
		        ulong local12 = 0

		        FMOD.RESULT rESULT = .loadPlugin(pluginPath, local4, local12) //(String filename, UInt32& handle, UInt32 priority)
		        System.Int32 local14 = rESULT.value__

		        if (rESULT == 13)
                    goto INSN_1815E7394
                endif

		        if (rESULT != 18)
                    goto INSN_1815E73CE
                endif

		        INSN_1815E7394:

		        System.String string = System.String.Concat(local3, "64") //(String str0, String str1)

		        System.String pluginPath2 = Stunlock.Fmod.RuntimeUtils.GetPluginPath(string) //(String pluginName)
		        ulong local19 = 0

		        FMOD.RESULT rESULT2 = .loadPlugin(pluginPath2, local4, local19) //(String filename, UInt32& handle, UInt32 priority)
		        System.Int32 local21 = rESULT2.value__

		        INSN_1815E73CE:

		        System.String string2 = System.String.Format("Loading plugin '{0}' from '{1}'", local3, pluginPath) //(String format, Object arg0, Object arg1)

		        this.CheckInitResult()
		    endif
            

		    .Dispose()

		    if (local25 != 0)
                goto INSN_1815E743B
            endif
		    return

		    INSN_1815E743B:



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void SetThreadAffinity()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void CheckInitResult(FMOD.RESULT result, System.String cause)

		if (result != 0)

		    System.Boolean isValid = .isValid()

		    if (isValid != False)

		        FMOD.RESULT rESULT = .release()

		        .clearHandle()
		    endif
            
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    System.String string = System.String.Concat()
		    System.Exception exception = new System.Exception()

		    exception..ctor(string) //(String message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Boolean get_IsInitialized()

		System.Boolean isValid = .isValid()
		return isValid



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Boolean HasBankLoaded(System.String loadedBank)
		System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank> loadedBanks = this.loadedBanks

		System.Boolean boolean = loadedBanks.ContainsKey(loadedBank) //(TKey key)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void Destroy()

		System.Boolean isValid = .isValid()

		if (isValid == False)
		    System.Int64 cachedStudioSystemHandle = Stunlock.Fmod.StudioManager.cachedStudioSystemHandle

		    System.TimeSpan timeSpan = System.TimeSpan.FromTicks(cachedStudioSystemHandle) //(Int64 value)
		    this.studioSystem = timeSpan
		endif
        

		System.Boolean isValid2 = .isValid()

		if (isValid2 == False)
            goto INSN_1815E60C9
        endif

		FMOD.RESULT rESULT = .release()

		.clearHandle()
		return

		INSN_1815E60C9:
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Guid PathToGUID(System.String path)
		ulong local2 = 0

		System.Boolean boolean = il2cppMethodInfo.StartsWith("{") //(String value)

		if (boolean == False)

		    FMOD.RESULT rESULT = .lookupID()

		    if (rESULT == 74)
                goto INSN_1815E76D7
            endif
		else

		    FMOD.RESULT rESULT2 = FMOD.Studio.Util.parseID()
		endif
        
		this. = local2
		return this
		throw new System.NullReferenceException()

		INSN_1815E76D7:
		Stunlock.Fmod.EventNotFoundException eventNotFoundException = new Stunlock.Fmod.EventNotFoundException()

		eventNotFoundException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	FMOD.Studio.EventDescription GetEventDescription(System.Guid guid)
		System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription> cachedDescriptions = this.cachedDescriptions

		System.Boolean boolean = cachedDescriptions.ContainsKey()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription> cachedDescriptions2 = this.cachedDescriptions

		    FMOD.Studio.EventDescription item = cachedDescriptions2.Item

		    System.Boolean isValid = .isValid()

		    if (isValid != False)
		        System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription> cachedDescriptions3 = this.cachedDescriptions

		        FMOD.Studio.EventDescription item2 = cachedDescriptions3.Item
		        return item2
		    endif
            

		    FMOD.RESULT eventByID = .getEventByID()

		    if (eventByID != 0)
                goto INSN_1815E6222
            endif

		    System.Boolean isValid2 = .isValid()

		    if (isValid2 == False)
                goto INSN_1815E620C
            endif
		    System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription> cachedDescriptions4 = this.cachedDescriptions

		    cachedDescriptions4.set_Item()

		    INSN_1815E620C:
		    return local3
		    throw new System.NullReferenceException()

		    INSN_1815E6222:
		    Stunlock.Fmod.EventNotFoundException eventNotFoundException = new Stunlock.Fmod.EventNotFoundException()

		    eventNotFoundException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Boolean TryCreateInstance(System.Guid guid, FMOD.Studio.EventInstance& instance)
		. = 18446744073709551614
		System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription> cachedDescriptions = this.cachedDescriptions

		System.Boolean boolean = cachedDescriptions.ContainsKey()

		if (boolean != False)
		    System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription> cachedDescriptions2 = this.cachedDescriptions

		    FMOD.Studio.EventDescription item = cachedDescriptions2.Item

		    System.Boolean isValid = .isValid()

		    if (isValid != False)
		        System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription> cachedDescriptions3 = this.cachedDescriptions

		        FMOD.Studio.EventDescription item2 = cachedDescriptions3.Item
		    else

		        FMOD.RESULT eventByID = .getEventByID()

		        if (eventByID != 0)
                    goto INSN_1815E797B
                endif

		        System.Boolean isValid2 = .isValid()

		        if (isValid2 != False)
		            System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription> cachedDescriptions4 = this.cachedDescriptions

		            cachedDescriptions4.set_Item()
		            ulong local31 = 0
		        endif
                
		        return local31

		        INSN_1815E797B:
		        Stunlock.Fmod.EventNotFoundException eventNotFoundException = new Stunlock.Fmod.EventNotFoundException()

		        eventNotFoundException..ctor()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void MuteAllEvents(System.Boolean muted)
		FMOD.Studio.System studioSystem = this.studioSystem

		FMOD.RESULT bus = .getBus()

		if (bus == 0)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void Update()

		System.Boolean isValid = .isValid()

		if (isValid != False)
		    System.Func`1<System.Boolean> renderNextAudioFrame = this.RenderNextAudioFrame

		    if (renderNextAudioFrame != 0)

		        System.Boolean boolean = renderNextAudioFrame.Invoke()

		        if (boolean == False)
                    goto INSN_1815E7BFC
                endif
		    endif
            

		    FMOD.RESULT rESULT = .update()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	Unity.Jobs.JobHandle UpdateAsync(Unity.Jobs.JobHandle dependency)

		System.Boolean isValid = .isValid()

		if (isValid != False)
		      = dependency.

		    if (Schedule != 0)

		        System.Boolean boolean = .Invoke()

		        if (boolean == False)
                    goto INSN_1815E7B65
                endif
		    endif
            
		      = dependency.

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<Stunlock.Fmod.StudioManager/UpdateStudioSystemJob>()
		else
		    ulong local7 = 0
		endif
        
		this. = local7
		return this



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void AddAudioRecordingDSP()
		ulong local1 = 0
		ulong local13 = 0

		System.Text.Encoding aSCII = System.Text.Encoding.ASCII

		System.Byte[] bytes = aSCII.GetBytes("AudioExport") //(String s)

		System.Array.Resize<System.Byte>()
		FMOD.DSP_READCALLBACK dSP_READCALLBACK = new FMOD.DSP_READCALLBACK()
		dSP_READCALLBACK.method_ptr = ReadAudioData
		dSP_READCALLBACK.method = ReadAudioData
		dSP_READCALLBACK.m_target = local1
		System.IntPtr method_ptr = dSP_READCALLBACK.method_ptr
		dSP_READCALLBACK.m_target = constant41
		System.Object m_target = dSP_READCALLBACK.m_target
		dSP_READCALLBACK.m_target = method_ptr
		System.IntPtr delegate_trampoline = dSP_READCALLBACK.delegate_trampoline
		dSP_READCALLBACK.m_target = m_target
		System.IntPtr method_code = dSP_READCALLBACK.method_code
		dSP_READCALLBACK.m_target = delegate_trampoline
		System.Reflection.MethodInfo original_method_info = dSP_READCALLBACK.original_method_info
		dSP_READCALLBACK.m_target = method_code
		System.Boolean method_is_virtual = dSP_READCALLBACK.method_is_virtual
		dSP_READCALLBACK.m_target = original_method_info
		  = dSP_READCALLBACK.
		dSP_READCALLBACK.m_target = method_is_virtual
		  = dSP_READCALLBACK.
		dSP_READCALLBACK.m_target = method_is_virtual
		  = dSP_READCALLBACK.
		dSP_READCALLBACK.m_target = original_method_info
		  = dSP_READCALLBACK.
		dSP_READCALLBACK.m_target = method_is_virtual
		  = dSP_READCALLBACK.
		  = dSP_READCALLBACK.
		dSP_READCALLBACK.m_target = original_method_info
		dSP_READCALLBACK.m_target = method_is_virtual
		dSP_READCALLBACK.m_target = dSP_READCALLBACK
		FMOD.System coreSystem = this.coreSystem
		 += 8

		FMOD.RESULT rESULT = .createDSP()

		if (rESULT != 0)

		    System.String string = rESULT.ToString()
		    local32 = rESULT

		    System.String string2 = System.String.Concat("CoreSystem.createDSP, Error setting up DSP for audio recording: ", string) //(String str0, String str1)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        
		System.Int64 local36 = 1
		 += 8

		FMOD.RESULT rESULT2 = .setBypass(local36) //(Boolean bypass)

		if (rESULT2 == 0)
            goto INSN_1815E55E9
        endif

		System.String string3 = local38.ToString()
		local41 = local38

		System.String string4 = System.String.Concat("AudioRecordingDSP.setBypass, Error setting up DSP for audio recording: ", string3) //(String str0, String str1)

		UnityEngine.Debug.LogError(string4) //(Object message)

		INSN_1815E55E9:
		System.Int64 local45 = 1
		 += 8

		FMOD.RESULT rESULT3 = .setActive(local45) //(Boolean active)

		if (rESULT3 == 0)
            goto INSN_1815E5696
        endif

		System.String string5 = local47.ToString()
		local50 = local47

		System.String string6 = System.String.Concat("AudioRecordingDSP.setActive, Error setting up DSP for audio recording: ", string5) //(String str0, String str1)

		UnityEngine.Debug.LogError(string6) //(Object message)

		INSN_1815E5696:

		System.String string7 = local60.ToString()
		local63 = local60

		System.String string8 = System.String.Concat("CoreSystem.getMasterChannelGroup, Error setting up DSP for audio recording: ", string7) //(String str0, String str1)

		UnityEngine.Debug.LogError(string8) //(Object message)

		System.String string9 = local71.ToString()
		local74 = local71

		System.String string10 = System.String.Concat("master.getDSP, Error setting up DSP for audio recording: ", string9) //(String str0, String str1)

		UnityEngine.Debug.LogError(string10) //(Object message)

		System.String string11 = local84.ToString()
		local87 = local84

		System.String string12 = System.String.Concat("masterDSP.getInput, Error setting up DSP for audio recording: ", string11) //(String str0, String str1)

		UnityEngine.Debug.LogError(string12) //(Object message)

		System.String string13 = local95.ToString()
		local98 = local95

		System.String string14 = System.String.Concat("masterDSPInput.getInput, Error setting up DSP for audio recording: ", string13) //(String str0, String str1)

		UnityEngine.Debug.LogError(string14) //(Object message)
		ulong local107 = 0
		System.Int32 1 = 1
		  = local107.

		System.String string15 = System.String.Concat()

		UnityEngine.Debug.LogError(string15) //(Object message)
		FMOD.DSP audioRecordingDSP = Stunlock.Fmod.StudioManager.AudioRecordingDSP

		System.String string16 = System.String.Concat()

		UnityEngine.Debug.LogError(string16) //(Object message)
		FMOD.DSP audioRecordingDSP2 = Stunlock.Fmod.StudioManager.AudioRecordingDSP

		System.String string17 = System.String.Concat()

		UnityEngine.Debug.LogError(string17) //(Object message)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void SetAudioRecordingByPass(System.Boolean value)
		 += 8

		FMOD.RESULT rESULT = .setBypass(value) //(Boolean bypass)
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Fmod.StudioManager
	System.Void .ctor()
		System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank> dictionary = new System.Collections.Generic.Dictionary`2<System.String,Stunlock.Fmod.StudioManager/LoadedBank>()

		dictionary..ctor()
		this.loadedBanks = dictionary
		Stunlock.Fmod.StudioManager/GuidComparer guidComparer = new Stunlock.Fmod.StudioManager/GuidComparer()

		guidComparer..ctor()
		System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription> dictionary2 = new System.Collections.Generic.Dictionary`2<System.Guid,FMOD.Studio.EventDescription>()

		dictionary2..ctor(guidComparer) //(IEqualityComparer`1 comparer)
		this.cachedDescriptions = dictionary2

		this.SetThreadAffinity()
		return


