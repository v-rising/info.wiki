Type: StationSounds


	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StationSounds
	static System.Void PlayOpenSound(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.Audio.StationMenuSounds>(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.Audio.StationMenuSounds componentData = .GetComponentData<ProjectM.Audio.StationMenuSounds>()
		    Stunlock.Fmod.FmodEventGuid closeSound = componentData.CloseSound

		    ProjectM.Audio.UIAudio.Play()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Audio.StationSounds
	static System.Void PlayCloseSound(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<ProjectM.Audio.StationMenuSounds>(entity) //(Entity entity)

		if (boolean != False)

		    ProjectM.Audio.StationMenuSounds componentData = .GetComponentData<ProjectM.Audio.StationMenuSounds>()
		    Stunlock.Fmod.FmodEventGuid closeSound = componentData.CloseSound

		    ProjectM.Audio.UIAudio.Play()
		endif
        
		return


