Type: DayNightCycleMoodSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DayNightCycleMoodSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		ulong local4 = 0

		Unity.Entities.World defaultWorld = ProjectM.WorldUtility.DefaultWorld

		ProjectM.Audio.StudioManagerSystem orCreateSystem = defaultWorld.GetOrCreateSystem<ProjectM.Audio.StudioManagerSystem>()
		this._StudioManagerSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DayNightCycleMoodSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local4 = 0

		System.Boolean boolean = base.HasSingleton<ProjectM.DayNightCycle>()

		if (boolean != False)

		    System.Boolean boolean2 = base.HasSingleton<ProjectM.Network.LocalUser>()

		    if (boolean2 != False)

		        Unity.Entities.Entity singletonEntity = .GetSingletonEntity()

		        Unity.Entities.EntityManager entityManager = base.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.CurrentMapZone>()

		        if (boolean3 != False)

		            Unity.Entities.Entity singletonEntity2 = .GetSingletonEntity()
		            ulong local14 = 0

		            Unity.Entities.EntityManager entityManager2 = base.EntityManager

		            ProjectM.DayNightCycle componentData = this.GetComponentData<ProjectM.DayNightCycle>(local14) //(Entity entity)
		            ulong local17 = 0
		            System.Int32 ambientBiome = componentData.AmbientBiome

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            ProjectM.DayNightCycleComponent/DataClient componentData2 = this.GetComponentData<ProjectM.DayNightCycleComponent/DataClient>(local17) //(Entity entity)
		            System.Boolean previousIsDay = componentData2.PreviousIsDay

		            System.Single timeSinceDayStart = this.TimeSinceDayStart

		            if ( != null)

		                System.Single timeSinceDayStart2 = this.TimeSinceDayStart

		                if ( != 0)

		                    if (ambientBiome <= timeSinceDayStart2)
                                goto INSN_182D554C3
                            endif
		                    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		                    [instruction error - managed method being called is null]

		                    System.Boolean boolean4 = .TryGetValue()

		                    if (boolean4 == False)
                                goto INSN_182D554C3
                            endif

		                    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		                else
		                    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem2 = this._PrefabCollectionSystem

		                    [instruction error - managed method being called is null]

		                    System.Boolean boolean5 = .TryGetValue()

		                    if (boolean5 == False)
                                goto INSN_182D554C3
                            endif

		                    Unity.Entities.EntityManager entityManager5 = base.EntityManager
		                endif
                        
		                ulong local45 = 0

		                UnityEngine.Quaternion identity = UnityEngine.Quaternion.identity

		                [instruction error - managed method being called is null]

		                ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		            endif
                    

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		            this.SetComponentData<ProjectM.DayNightCycleComponent/DataClient>()
		            ProjectM.Audio.StudioManagerSystem _StudioManagerSystem = this._StudioManagerSystem
		            Stunlock.Fmod.StudioManager StudioManager = _StudioManagerSystem.<StudioManager>k__BackingField

		            System.Boolean isInitialized = StudioManager.IsInitialized

		            if (isInitialized == False)
                        goto INSN_182D5557E
                    endif
		            ProjectM.Audio.StudioManagerSystem _StudioManagerSystem2 = this._StudioManagerSystem
		            Stunlock.Fmod.StudioManager StudioManager2 = _StudioManagerSystem2.<StudioManager>k__BackingField

		            FMOD.RESULT rESULT = StudioManager.setParameterByName()
		        endif
                
		        return
		    endif
            
		    ProjectM.Audio.StudioManagerSystem _StudioManagerSystem3 = this._StudioManagerSystem
		    Stunlock.Fmod.StudioManager StudioManager3 = _StudioManagerSystem3.<StudioManager>k__BackingField

		    System.Boolean isInitialized2 = StudioManager3.IsInitialized

		    if (isInitialized2 == False)
                goto INSN_182D5557E
            endif
		    ProjectM.Audio.StudioManagerSystem _StudioManagerSystem4 = this._StudioManagerSystem
		    Stunlock.Fmod.StudioManager StudioManager4 = _StudioManagerSystem4.<StudioManager>k__BackingField
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DayNightCycleMoodSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DayNightCycleMoodSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalUser>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LocalUser_3 = constant13
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DayNightCycle>()
		local5[0] = componentType2

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_DayNightCycle_4 = constant19
		return
		throw new System.NullReferenceException()


