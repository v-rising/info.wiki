Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAllWithBuff_Cast/Server
	static System.Void OnCastEnd(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.AbilityCastEndedData& data)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		if (data.WasInterrupted == local4)

		    System.Boolean boolean = game.TryGetComponent<ProjectM.EntityOwner>()

		    if (boolean != False)

		        System.Boolean boolean2 = game.TryGetComponent<ProjectM.EntityAimData>(local3, local4) //(Entity entity, T& component)

		        if (boolean2 != False)

		            System.Boolean boolean3 = game.TryGetComponent<Unity.Transforms.Translation>(local3, local4) //(Entity entity, T& component)

		            if (boolean3 != False)

		                System.Boolean boolean4 = .TryGetAimDirectionProjectile()

		                if (boolean4 == False)
		                endif
                        

		                System.Boolean boolean5 = game.TryGetComponent<ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAllWithBuff_Cast_DataServer>()

		                if (boolean5 == False)
                            goto INSN_1825183AD
                        endif

		                Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean6 = .MoveNext()

		                if (boolean6 == False)
                            goto INSN_182518382
                        endif

		                T current = .Current

		                System.Boolean boolean7 = game.HasBuff()

		                if (boolean7 == False)
                            goto INSN_1825182E0
                        endif

		                System.Boolean boolean8 = game.TryInstantiateBuffEntityImmediate()

		                if (boolean8 != False)
                            goto INSN_1825182E0
                        endif

		                INSN_182518382:

		                .Dispose()

		                if (local28 != 0)
                            goto INSN_1825183C7
                        endif
		            endif
                    
		            return

		            INSN_1825183C7:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAllWithBuff_Cast/Server
	System.Void .ctor()

		base..ctor()
		return


