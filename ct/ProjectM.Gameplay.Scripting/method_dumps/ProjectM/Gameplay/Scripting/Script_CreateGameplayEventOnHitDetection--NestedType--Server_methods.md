Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local4 = 0

		ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection_DataServer>()

		Unity.Transforms.Translation component2 = .GetComponent<Unity.Transforms.Translation>()
		  = component2.

		Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()

		System.Boolean boolean = game.TryGetBuffer<ProjectM.HitColliderCast>()

		if (boolean != False)
		    ulong local12 = 0

		    System.Int32 length = .Length

		    if (local12 < length)
		        System.Boolean local14 = constant27 == 0

		        if ( == local14)

		            T item = .Item

		            [instruction error - managed method being called is null]
		              = .

		            T item2 = .Item
		              = .
		              = .
		              = .
		              = .
		              = .

		            if (item2 == 2)

		                T item3 = .Item
		                  = .
		                  = .
		                  = .
		                  = .
		                  = .

		                Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()

		                Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		                System.Boolean boolean2 = .MoveNext()

		                if (boolean2 != False)

		                    T current = .Current

		                    System.Boolean boolean3 = ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection/Server.EventHitDetectionTrigger()

		                    if (boolean3 != False)

		                        if (constant27 == 0)
		                            local4 += 1
		                        else
		                            local4 += 1
		                        endif
                                

		                        .Dispose()

		                        if (local8 != 0)
                                    goto INSN_183455114
                                endif

		                        if (local4 == 0)
                                    goto INSN_1834546C4
                                endif
		                        System.Int32 -1 = 4294967295

		                        if ( != 810)
                                    goto INSN_1834546C4
                                endif
		                        local12 += 1
		                    endif
                            

		                    T item4 = .Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    if (item4 != 0)
                                goto INSN_1834549F4
                            endif

		                    T item5 = .Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    T item6 = .Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInCone = ProjectM.Scripting.Game/Physics.GetEntitiesInCone()

		                    Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		                    System.Boolean boolean4 = .MoveNext()

		                    if (boolean4 == False)
                                goto INSN_183454969
                            endif

		                    T current2 = .Current

		                    System.Boolean boolean5 = ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection/Server.EventHitDetectionTrigger()

		                    if (boolean5 == False)
                                goto INSN_1834548E0
                            endif

		                    if (constant27 != 0)
                                goto INSN_1834548E0
                            endif
		                    local4 += 1

		                    INSN_183454969:
		                    local4 += 1

		                    .Dispose()

		                    if (local8 != 0)
                                goto INSN_18345511F
                            endif

		                    if (local4 == 0)
                                goto INSN_1834549F4
                            endif
		                    System.Int32 -1 = 4294967295

		                    if ( != 810)
                                goto INSN_1834549F4
                            endif
		                    local12 += 1

		                    INSN_1834549F4:

		                    T item7 = .Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    if (item7 != 1)
                                goto INSN_183454DD4
                            endif

		                    T item8 = .Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    T item9 = .Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    T item10 = .Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInBox = ProjectM.Scripting.Game/Physics.GetEntitiesInBox()

		                    Unity.Collections.NativeArray`1/Enumerator<T> enumerator3 = .GetEnumerator()

		                    System.Boolean boolean6 = .MoveNext()

		                    if (boolean6 == False)
                                goto INSN_183454D49
                            endif

		                    T current3 = .Current

		                    System.Boolean boolean7 = ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection/Server.EventHitDetectionTrigger()

		                    if (boolean7 == False)
                                goto INSN_183454CC0
                            endif

		                    if (constant109 != 0)
                                goto INSN_183454CC0
                            endif
		                    local76 += 1

		                    INSN_183454D49:
		                    local76 += 1

		                    .Dispose()

		                    if (local8 != 0)
                                goto INSN_18345512A
                            endif

		                    if (local76 == 0)
                                goto INSN_183454DD4
                            endif
		                    System.Int32 local113 = local76 - 1

		                    if ( != 810)
                                goto INSN_183454DD4
                            endif
		                    local12 += 1

		                    INSN_183454DD4:

		                    T item11 = .Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    if (item11 != 3)
                                goto INSN_1834550D7
                            endif

		                    T item12 = .Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    T item13 = .Item
		                      = .
		                      = .
		                      = .
		                      = .
		                      = .

		                    Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInDonut = ProjectM.Scripting.Game/Physics.GetEntitiesInDonut()

		                    Unity.Collections.NativeArray`1/Enumerator<T> enumerator4 = .GetEnumerator()

		                    System.Boolean boolean8 = .MoveNext()

		                    if (boolean8 == False)
                                goto INSN_183455059
                            endif

		                    T current4 = .Current

		                    System.Boolean boolean9 = ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection/Server.EventHitDetectionTrigger()

		                    if (boolean9 == False)
                                goto INSN_183454FD0
                            endif

		                    if (constant154 != 0)
                                goto INSN_183454FD0
                            endif
		                    local113 += 1

		                    INSN_183455059:
		                    local113 += 1

		                    .Dispose()

		                    if (local8 != 0)
                                goto INSN_183455135
                            endif

		                    if (local113 == 0)
                                goto INSN_1834550D7
                            endif
		                    System.Int32 local143 = local113 - 1
		                    local113 = local143
		                    if ( == 810) local113 = local143

		                    INSN_1834550D7:
		                    local12 += 1
		                endif
                        
		                return

		                INSN_183455114:

		                INSN_18345511F:

		                INSN_18345512A:

		                INSN_183455135:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection/Server
	static System.Boolean EventHitDetectionTrigger(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer self, Unity.Entities.Entity targetHit)

		ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection_DataServer>()
		System.Int32 eventId = component.GameplayEventId.EventId

		System.Boolean boolean = game.TryGetComponent<ProjectM.EntityCategory>()

		if (boolean != False)

		    if (local3 == )

		        if (local3 == constant13)

		            ProjectM.EntityOwner component2 = game.GetComponent<ProjectM.EntityOwner>()

		            Unity.Transforms.Translation component3 = .GetComponent<Unity.Transforms.Translation>()
		              = component3.

		            Unity.Transforms.Translation component4 = .GetComponent<Unity.Transforms.Translation>()
		              = component4.

		            Unity.Transforms.Rotation component5 = .GetComponent<Unity.Transforms.Rotation>()

		            game.CreateGameplayEvent()
		            return True
		        endif
                
		        ulong local16 = 0
		        return local16



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_CreateGameplayEventOnHitDetection/Server
	System.Void .ctor()

		base..ctor()
		return


