Type: StationMenuSoundsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.StationMenuSoundsAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		Stunlock.Fmod.FmodEvent openSound = this.OpenSound
		ulong local5 = 0
		Stunlock.Fmod.FmodEvent closeSound = this.CloseSound
		ProjectM.UISoundMapping soundMapping = this.SoundMapping
		ulong local9 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(soundMapping, local9) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.UISoundMapping soundMapping2 = this.SoundMapping
		    ProjectM.UISoundType openSoundEvent = this.OpenSoundEvent

		    System.Boolean boolean2 = soundMapping2.TryGetFmodEvent(openSoundEvent, local5) //(UISoundType type, FmodEvent& fmodEvent)

		    if (boolean2 != False)
		    endif
            
		    ProjectM.UISoundMapping soundMapping3 = this.SoundMapping
		    ulong local17 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Inequality(soundMapping3, local17) //(Object x, Object y)

		    if (boolean3 == False)
                goto INSN_184B9DD8A
            endif
		    ProjectM.UISoundMapping soundMapping4 = this.SoundMapping
		    ProjectM.UISoundType closeSoundEvent = this.CloseSoundEvent

		    System.Boolean boolean4 = soundMapping4.TryGetFmodEvent(closeSoundEvent, local5) //(UISoundType type, FmodEvent& fmodEvent)

		    if (boolean4 == False)
                goto INSN_184B9DD8A
            endif

		    INSN_184B9DD8A:

		    Stunlock.Fmod.FmodEventGuid fmodEventGuid = .ToFmodEventGuid()

		    Stunlock.Fmod.FmodEventGuid fmodEventGuid2 = .ToFmodEventGuid()

		    System.Boolean boolean5 = .AddComponentData<ProjectM.Audio.StationMenuSounds>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StationMenuSoundsAuthoring
	System.Void .ctor()

		base..ctor()
		return


