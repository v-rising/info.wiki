Type: MusicAmbienceSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceSystem
	System.Void OnCreate()
		ulong local1 = 0

		Unity.Entities.World world = base.World

		ProjectM.Audio.StudioManagerSystem existingSystem = world.GetExistingSystem<ProjectM.Audio.StudioManagerSystem>()
		this._StudioManagerSystem = existingSystem

		ProjectM.Audio.MusicAmbienceSettingsAsset musicAmbienceSettingsAsset = UnityEngine.Resources.Load<ProjectM.Audio.MusicAmbienceSettingsAsset>("MusicAmbienceSettings") //(String path)

		..ctor()

		..ctor()
		System.String ambienceParameterName = musicAmbienceSettingsAsset.AmbienceParameterName
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		System.String musicParameterName = musicAmbienceSettingsAsset.MusicParameterName
		ProjectM.Audio.MusicAmbienceSystem.MusicInstance = _StudioManagerSystem
		ProjectM.Audio.MusicAmbienceSystem.MusicInstance = musicParameterName
		. = local1
		ulong local13 = 0
		. = local13
		. = local13
		. = local13
		. = local13
		. = local13
		. = 1
		. = local13
		. = local13
		. = local13
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem2 = this._StudioManagerSystem
		ProjectM.Audio.MusicAmbienceSystem.AmbienceInstance = _StudioManagerSystem2
		ProjectM.Audio.MusicAmbienceSystem.MusicInstance = ambienceParameterName
		. = local1
		ulong local15 = 0
		. = local15
		. = local15
		. = local15
		. = local15
		. = local15
		. = 1
		. = local15
		. = local15
		. = local15
		System.Action`1<UnityEngine.Rendering.VolumeStack> onVolumeStackUpdated = UnityEngine.Rendering.VolumeManager.OnVolumeStackUpdated
		System.Action`1<UnityEngine.Rendering.VolumeStack> action = new System.Action`1<UnityEngine.Rendering.VolumeStack>()

		action..ctor(this, {'OnVolumeStackUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Combine(onVolumeStackUpdated, action) //(Delegate a, Delegate b)
		ulong local20 = 0

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1835D8786
            endif
		endif
        
		 += 8
		UnityEngine.Rendering.VolumeManager.s_Instance = local20
		return
		throw new System.NullReferenceException()

		INSN_1835D8786:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceSystem
	System.Void OnDestroy()

		if (constant1 == 0)
		endif
        
		System.Action`1<UnityEngine.Rendering.VolumeStack> onVolumeStackUpdated = UnityEngine.Rendering.VolumeManager.OnVolumeStackUpdated
		System.Action`1<UnityEngine.Rendering.VolumeStack> action = new System.Action`1<UnityEngine.Rendering.VolumeStack>()

		action..ctor(this, {'OnVolumeStackUpdate' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		System.Delegate delegate = System.Delegate.Remove(onVolumeStackUpdated, action) //(Delegate source, Delegate value)

		if (delegate == 0)
            goto INSN_1835D8885
        endif

		if (delegate == 0)
            goto INSN_1835D8921
        endif

		INSN_1835D8885:
		 += 8
		UnityEngine.Rendering.VolumeManager.s_Instance = delegate
		 += 32

		System.Boolean isValid = .isValid()

		if (isValid == False)
            goto INSN_1835D88D8
        endif
		System.Int32 1 = 1

		FMOD.RESULT rESULT = .stop(1) //(STOP_MODE mode)

		FMOD.RESULT rESULT2 = .release()

		INSN_1835D88D8:

		System.Boolean isValid2 = .isValid()

		if (isValid2 == False)
            goto INSN_1835D8911
        endif
		System.Int32 1 = 1

		FMOD.RESULT rESULT3 = .stop(1) //(STOP_MODE mode)

		FMOD.RESULT rESULT4 = .release()

		INSN_1835D8911:
		return

		INSN_1835D8921:



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceSystem
	System.Void OnVolumeStackUpdate(UnityEngine.Rendering.VolumeStack volumeStack)

		ProjectM.Audio.StunlockMusicVolumeComponent component = volumeStack.GetComponent<ProjectM.Audio.StunlockMusicVolumeComponent>()
		ulong local3 = 0
		ulong local5 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local5) //(Object x, Object y)

		if (boolean != False)
		    ulong local7 = 0
		    UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> asset = component.Asset

		    System.Boolean boolean2 = UnityEngine.Rendering.VolumeParameter`1.op_Inequality(asset, local7) //(VolumeParameter`1 lhs, T rhs)

		    if (boolean2 != False)
		        UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> asset2 = component.Asset

		        System.Boolean overrideState = asset2.overrideState

		        if (overrideState != False)
		            UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> asset3 = component.Asset

		            ProjectM.Audio.StunlockMusicAmbienceAsset value = asset3.value
		            ulong local15 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Inequality(value, local15) //(Object x, Object y)

		            if (boolean3 != False)
		                UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> asset4 = component.Asset
		                ulong local18 = 0

		                ProjectM.Audio.StunlockMusicAmbienceAsset value2 = asset4.value
		                System.Single track = value2.Track
		            endif
                    
		            ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		            System.Boolean playMusic = _StudioManagerSystem.PlayMusic
		            . = playMusic
		            . = local3

		            ProjectM.Audio.StunlockAmbienceVolumeComponent component2 = volumeStack.GetComponent<ProjectM.Audio.StunlockAmbienceVolumeComponent>()
		            ulong local26 = 0
		            ulong local28 = 0

		            System.Boolean boolean4 = UnityEngine.Object.op_Inequality(component2, local28) //(Object x, Object y)

		            if (boolean4 == False)
                        goto INSN_1835D8CEE
                    endif
		            ulong local30 = 0
		            UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> asset5 = component2.Asset

		            System.Boolean boolean5 = UnityEngine.Rendering.VolumeParameter`1.op_Inequality(asset5, local30) //(VolumeParameter`1 lhs, T rhs)

		            if (boolean5 == False)
                        goto INSN_1835D8CEE
                    endif
		            UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> asset6 = component2.Asset

		            System.Boolean overrideState2 = asset6.overrideState

		            if (overrideState2 == False)
                        goto INSN_1835D8CEE
                    endif
		            UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> asset7 = component2.Asset

		            ProjectM.Audio.StunlockMusicAmbienceAsset value3 = asset7.value
		            ulong local38 = 0

		            System.Boolean boolean6 = UnityEngine.Object.op_Inequality(value3, local38) //(Object x, Object y)

		            if (boolean6 == False)
                        goto INSN_1835D8CEE
                    endif
		            UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockMusicAmbienceAsset> asset8 = component2.Asset

		            ProjectM.Audio.StunlockMusicAmbienceAsset value4 = asset8.value

		            INSN_1835D8CEE:
		            ulong local44 = 0

		            System.Boolean boolean7 = UnityEngine.Object.op_Inequality(component2, local44) //(Object x, Object y)

		            if (boolean7 == False)
                        goto INSN_1835D8DEA
                    endif
		            ulong local46 = 0
		            UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockIndoorAmbienceAsset> indoorAsset = component2.IndoorAsset

		            System.Boolean boolean8 = UnityEngine.Rendering.VolumeParameter`1.op_Inequality(indoorAsset, local46) //(VolumeParameter`1 lhs, T rhs)

		            if (boolean8 == False)
                        goto INSN_1835D8DEA
                    endif
		            UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockIndoorAmbienceAsset> indoorAsset2 = component2.IndoorAsset

		            System.Boolean overrideState3 = indoorAsset2.overrideState

		            if (overrideState3 == False)
                        goto INSN_1835D8DEA
                    endif
		            UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockIndoorAmbienceAsset> indoorAsset3 = component2.IndoorAsset

		            ProjectM.Audio.StunlockIndoorAmbienceAsset value5 = indoorAsset3.value
		            ulong local54 = 0

		            System.Boolean boolean9 = UnityEngine.Object.op_Inequality(value5, local54) //(Object x, Object y)

		            if (boolean9 == False)
                        goto INSN_1835D8DEA
                    endif
		            UnityEngine.Rendering.VolumeParameter`1<ProjectM.Audio.StunlockIndoorAmbienceAsset> indoorAsset4 = component2.IndoorAsset

		            ProjectM.Audio.StunlockIndoorAmbienceAsset value6 = indoorAsset4.value

		            INSN_1835D8DEA:

		            UnityEngine.Rendering.HighDefinition.WorldVFXVolumeComponent component3 = volumeStack.GetComponent<UnityEngine.Rendering.HighDefinition.WorldVFXVolumeComponent>()
		            ulong local60 = 0

		            System.Boolean boolean10 = UnityEngine.Object.op_Inequality(component3, local60) //(Object x, Object y)

		            if (boolean10 == False)
                        goto INSN_1835D8E80
                    endif
		            UnityEngine.Rendering.ClampedFloatParameter rain = component3.Rain

		            System.Single value7 = rain.value
		            UnityEngine.Rendering.ClampedFloatParameter snow = component3.Snow

		            System.Single value8 = snow.value

		            INSN_1835D8E80:
		            . = constant111
		            return
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceSystem
	System.Void OnUpdate()
		ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		System.Boolean isInitialized = StudioManager.IsInitialized

		if (isInitialized != False)

		    .Update()
		     += 96

		    .Update()
		    return
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.MusicAmbienceSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


