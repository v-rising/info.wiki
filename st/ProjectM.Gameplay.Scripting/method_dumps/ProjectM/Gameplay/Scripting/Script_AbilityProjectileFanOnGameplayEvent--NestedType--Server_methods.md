Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnGameplayEvent/Server
	static System.Void SpawnProjectileFan(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Mathematics.Random random = ProjectM.RandomHelper.Create()
		System.UInt32 local7 = random.state

		game.SetComponentImmediate<Unity.Transforms.Rotation>()

		if (random != 0)

		    game.SetComponentImmediate<Unity.Transforms.Rotation>()

		    if (random != 0)

		        game.SetComponentImmediate<Unity.Transforms.Rotation>()

		        if (random != 0)

		            game.SetComponentImmediate<Unity.Transforms.Rotation>()

		            if (random != 0)

		                System.Boolean boolean = game.TryGetAimDirectionPlane()
		                ulong local10 = 0

		                if (boolean == False)
		                else
		                endif
                        

		                Unity.Mathematics.quaternion quaternion = Unity.Mathematics.quaternion.LookRotation()

		                game.SetComponentImmediate<Unity.Transforms.Rotation>()

		                if (quaternion == 0)
                            goto INSN_180D4943D
                        endif

		                if (local3 != 0)
                            goto INSN_180D4943D
                        endif

		                INSN_180D4943D:
		                System.Int32 -1 = 4294967295

		                Unity.Mathematics.quaternion quaternion2 = Unity.Mathematics.quaternion.AxisAngle()
		                System.Single local21 = local3 * 0.5

		                Unity.Mathematics.quaternion quaternion3 = Unity.Mathematics.quaternion.AxisAngle()

		                Unity.Mathematics.quaternion quaternion4 = Unity.Mathematics.math.mul()

		                game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityProjectileFanOnGameplayEvent_DataServer>()

		                if (local3 <= 0)
                            goto INSN_180D497C9
                        endif
		                ulong local28 = 0

		                [instruction error - managed method being called is null]

		                [instruction error - managed method being called is null]

		                if (local3 == 0)
                            goto INSN_180D49653
                        endif

		                if (local3 >= 0)
                            goto INSN_180D49646
                        endif
		                local3 += 1

		                INSN_180D49646:

		                if (local3 != 0)
                            goto INSN_180D49653
                        endif

		                INSN_180D49653:

		                Unity.Entities.Entity entity = game.InstantiateEntityImmediate()

		                game.AddComponentData<ProjectM.Shared.SpellGroup>(entity, local3) //(Entity entity, T componentData)

		                game.SetComponentImmediate<ProjectM.Gameplay.Scripting.AbilityProjectileFanOnGameplayEvent_DataServer>(entity, local3) //(Entity entity, T component)

		                if (entity == 0)
                            goto INSN_180D49790
                        endif

		                if (local3 <= local10)
                            goto INSN_180D49771
                        endif

		                Unity.Mathematics.quaternion quaternion5 = Unity.Mathematics.quaternion.AxisAngle()

		                Unity.Mathematics.quaternion quaternion6 = Unity.Mathematics.math.mul()

		                INSN_180D49771:

		                game.SetComponentImmediate<Unity.Transforms.Rotation>(entity, local3) //(Entity entity, T component)

		                INSN_180D49790:

		                Unity.Mathematics.quaternion quaternion7 = Unity.Mathematics.math.mul()
		                local4 += 1

		                INSN_180D497C9:
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_AbilityProjectileFanOnGameplayEvent/Server
	System.Void .ctor()

		base..ctor()
		return


