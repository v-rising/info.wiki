Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Pulverize/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		Unity.Entities.Entity owner = game.GetOwner()

		ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared>()
		ProjectM.MainDamageType mainType = component.PulverizeDamage.MainType
		ProjectM.EntityTypeModifiers materialModifiers = component.PulverizeDamage.MaterialModifiers
		System.Single beast = component.PulverizeDamage.MaterialModifiers.Beast
		System.Single reinforcedStructure = component.PulverizeDamage.MaterialModifiers.ReinforcedStructure
		System.Single wood = component.PulverizeDamage.MaterialModifiers.Wood
		System.Single vBlood = component.PulverizeDamage.MaterialModifiers.VBlood
		System.Single rawDamageValue = component.PulverizeDamage.RawDamageValue
		ProjectM.SequenceState sequenceState = component.SequenceState
		ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate statChangeCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/StatChangeCallbackDelegate()
		ulong local16 = 0

		statChangeCallbackDelegate..ctor(local16, {'OnDamageDealt' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		ProjectM.Scripting.ListenerId listenerId = game.AddStatChangeListener()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Pulverize/Server
	static System.Void OnDamageDealt(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.StatChangeEvent& statChangeEvent)

		if (statChangeEvent.StatType == 0)
		    ulong local3 = 0

		    if (local3 > statChangeEvent.Change)
		        Unity.Entities.Entity source = statChangeEvent.Source

		        ProjectM.EntityOwner component = game.GetComponent<Unity.Transforms.Translation>(source) //(Entity entity)

		        if (component != 0)

		            ProjectM.YieldResourceSource component2 = game.GetComponent<Unity.Transforms.Translation>(source) //(Entity entity)

		            if (component2 != 0)
		                Unity.Entities.Entity entity = statChangeEvent.Entity

		                ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared component3 = game.GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared>()
		                ulong local9 = 0

		                [instruction error - managed method being called is null]

		                if (component3 != 0)

		                    ProjectM.EntityCategory component4 = game.GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared>(entity) //(Entity entity)

		                    if (component4 != 0)

		                        ProjectM.YieldResourcesOnDamageTaken component5 = game.GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared>(entity) //(Entity entity)

		                        if (component5 != 0)

		                            ProjectM.UnitLevel component6 = game.GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared>(entity) //(Entity entity)

		                            if (component6 != 0)

		                                ProjectM.Health component7 = game.GetComponent<ProjectM.Gameplay.Scripting.BloodBuff_Worker_Pulverize_DataShared>(entity) //(Entity entity)

		                                if (component7 != 0)

		                                    ProjectM.EntityCategory component8 = game.GetComponent<ProjectM.EntityCategory>(entity) //(Entity entity)

		                                    if (component8 == 1)

		                                        ProjectM.Health component9 = .GetComponent<ProjectM.Health>()
		                                        ProjectM.ModifiableFloat maxHealth = component9.MaxHealth

		                                        Unity.Entities.Entity owner = game.GetOwner()

		                                        ProjectM.Blood component10 = .GetComponent<ProjectM.Blood>()

		                                        System.Single bloodMoonBuffBonus = game.GetBloodMoonBuffBonus()
		                                        Unity.Mathematics.Random random = game.Random
		                                        local37 = bloodMoonBuffBonus
		                                        System.UInt32 local41 = random.state
		                                        game.Random = local41

		                                        Unity.Transforms.Translation component11 = .GetComponent<Unity.Transforms.Translation>()
		                                          = component11.

		                                        Unity.Transforms.Rotation component12 = .GetComponent<Unity.Transforms.Rotation>()

		                                        game.PlaySequenceOnPosition()

		                                        game.DealDamage()

		                                        System.Boolean boolean = game.TryInstantiateBuffEntityImmediate()
		                                    endif
                                            
		                                endif
                                        
		                            endif
                                    
		                            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Worker_Pulverize/Server
	System.Void .ctor()

		base..ctor()
		return


