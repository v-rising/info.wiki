Type: IdleAISoundComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundComponent
	static System.Single AudioVolumeConvertRatioToDecibel(System.Single volumeRatio)

		System.Single single = UnityEngine.Mathf.Log()
		System.Single local3 = single * 6.0206
		return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundComponent
	static System.Single AudioVolumeConvertDecibelToRatio(System.Single volumeDecibel)
		System.Single local1 = volumeDecibel / 6.0206



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundComponent
	static System.Single AudioPitchSemitonesToRatio(System.Single pitchSemitones)

		if (constant1 == 0)
		endif
        
		System.Single audioPitchSemitonesToRatioScale = ProjectM.Audio.IdleAISoundComponent.audioPitchSemitonesToRatioScale



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundComponent
	static System.Single AudioPitchRatioToSemitones(System.Single pitchRatio)

		System.Single single = UnityEngine.Mathf.Log()
		pitchRatio = single
		System.Single local3 = pitchRatio * 12
		single = local3
		return single



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		System.Collections.Generic.List`1<ProjectM.Audio.IdleAISoundComponent/IdleSound> idleSounds = this.IdleSounds

		if ( > 0)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Audio.IdleAISoundBuffer> dynamicBuffer = .AddBuffer<ProjectM.Audio.IdleAISoundBuffer>(entity) //(Entity entity)
		    ulong local7 = 0
		    System.Collections.Generic.List`1<ProjectM.Audio.IdleAISoundComponent/IdleSound> idleSounds2 = this.IdleSounds

		    while (local7 < )
		        ulong local10 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = idleSounds2._items
		        ulong local12 = 0
		        T t = _items[local7]

		        [instruction error - managed method being called is null]

		        Stunlock.Fmod.FmodEventGuid fmodEventGuid = local12.ToFmodEventGuid()
		        ulong local16 = 0

		        System.Single single = ProjectM.Audio.IdleAISoundComponent.AudioPitchSemitonesToRatio()

		        System.Int32 int32 = .Add(local16) //(T elem)
		        System.Collections.Generic.List`1<ProjectM.Audio.IdleAISoundComponent/IdleSound> idleSounds3 = this.IdleSounds
		        local7 += 1
		        local7 += 32
		    endwhile
            
		    ulong local20 = 0

		    System.Boolean boolean = local7.AddComponentData<ProjectM.Audio.UninitializedAISound>(entity, local20) //(Entity entity, T componentData)
		    ulong local22 = 0

		    System.Boolean boolean2 = local7.AddComponentData<ProjectM.Audio.IdleAISound>(entity, local22) //(Entity entity, T componentData)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundComponent
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Audio.IdleAISoundComponent/IdleSound> list = new System.Collections.Generic.List`1<ProjectM.Audio.IdleAISoundComponent/IdleSound>()

		list..ctor()
		this.IdleSounds = list

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.IdleAISoundComponent
	static System.Void .cctor()
		ProjectM.Audio.IdleAISoundComponent.audioPitchSemitonesToRatioScale = 

		System.Single single = UnityEngine.Mathf.Log(0.0833333358168602, 0.0833333358168602) //(Single f, Single p)
		ProjectM.Audio.IdleAISoundComponent.audioPitchRatioToSemitonesScale = single
		return


