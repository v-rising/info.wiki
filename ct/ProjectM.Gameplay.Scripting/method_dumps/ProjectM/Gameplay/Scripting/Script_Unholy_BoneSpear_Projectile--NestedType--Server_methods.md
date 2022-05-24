Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile_DataServer>()
		ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate triggerCallbackDelegate = new ProjectM.Scripting.ServerScriptMapper/TriggerCallbackDelegate()
		ulong local6 = 0

		triggerCallbackDelegate..ctor(local6, {'OnTrigger' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ulong local7 = 0

		ProjectM.Scripting.TriggerId triggerId = ProjectM.Scripting.Game/Physics.CreateSphereTrigger()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile/Server
	static System.Void OnTrigger(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> hits)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local5 = 0

		ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile_DataServer>()
		ProjectM.PrefabGUID buffType = component.BuffType

		ProjectM.EntityTypeModifiers default = ProjectM.EntityTypeModifiers.Default

		while (local3 < )
		    System.Int32 0 = 0
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local12 = 0

		    [instruction error - managed method being called is null]

		    game.SetComponentImmediate<ProjectM.LifeTime>()

		    if (constant24 != 0)

		        [instruction error - managed method being called is null]

		        if (constant24 == 0)

		            game.SetComponentImmediate<ProjectM.LifeTime>()

		            if (constant24 != 0)

		                game.SetComponentImmediate<ProjectM.LifeTime>()

		                if (constant24 != 0)

		                    Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		                      = component2.

		                    Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()

		                    Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()

		                    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                    System.Boolean boolean = .MoveNext()

		                    if (boolean != False)

		                        T current = .Current

		                        if (constant58 != 0)

		                            ProjectM.Buffable component4 = game.GetComponent<Unity.Transforms.Rotation>()

		                            if (component4 != 0)

		                                Unity.Entities.Entity owner = game.GetOwner()
		                                System.Int32 local33 = buffType.GuidHash

		                                System.Boolean boolean2 = game.TryInstantiateBuffEntityImmediate()

		                                if (boolean2 == False)
                                            goto INSN_183789C89
                                        endif

		                                ProjectM.LifeTime component5 = game.GetComponent<ProjectM.LifeTime>(local3) //(Entity entity)

		                                game.SetComponentImmediate<ProjectM.LifeTime>(local3, component5) //(Entity entity, T component)

		                                INSN_183789C89:
		                                local3 += 1
		                            else
		                                local3 += 1
		                                ulong local38 = 0
		                            endif
                                    

		                            .Dispose()

		                            if (local3 != 0)
                                        goto INSN_183789E04
                                    endif

		                            if (local3 == 0)
                                        goto INSN_183789D65
                                    endif
		                            System.Int32 -1 = 4294967295

		                            if (constant71 == 378)
                                        goto INSN_183789DDE
                                    endif

		                            INSN_183789D65:

		                            .PlaySequenceOnPosition()

		                            .Destroy()
		                        endif
                                
		                        local3 += 1
		                    endwhile
                            
		                    return

		                    INSN_183789E04:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Unholy_BoneSpear_Projectile/Server
	System.Void .ctor()

		base..ctor()
		return


