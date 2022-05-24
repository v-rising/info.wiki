Type: ClientEventValidation


	Generated Pseudocode:

	Declaring Type: ProjectM.ClientEventValidation
	static System.Boolean CouldReasonablyInteractWith(Unity.Entities.Entity interactor, Unity.Entities.Entity interacted, Unity.Entities.EntityManager entityManager, ProjectM.TeamCheckerMain& teamChecker)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamChecker._TeamsChecked

		System.Boolean isAllies = .IsAllies(interactor, interacted) //(Entity selfEntity, Entity targetEntity)

		if (isAllies != False)

		    Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData.

		    Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>()
		      = componentData2.
		    return True
		endif
        
		ulong local10 = 0
		return local10



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientEventValidation
	static System.Boolean IsInteractingWithInventory(Unity.Entities.Entity interactor, Unity.Entities.Entity inventory, Unity.Entities.EntityManager entityManager)
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]

		if (local3 == 0)

		    System.Boolean boolean = interactor.HasComponent<ProjectM.FeedableInventory>(inventory) //(Entity entity)

		    if (boolean == False)

		        System.Boolean boolean2 = interactor.HasComponent<ProjectM.InteractedUpon>(inventory) //(Entity entity)

		        if (boolean2 == False)

		            System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Attach>()

		            if (boolean3 == False)
                        goto INSN_1849BF95E
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean3 != False)
                        goto INSN_1849BF962
                    endif

		            System.Boolean boolean4 = interactor.HasComponent<ProjectM.FeedableInventory>(interactor) //(Entity entity)

		            if (boolean4 != False)
                        goto INSN_1849BF962
                    endif

		            System.Boolean boolean5 = interactor.HasComponent<ProjectM.InteractedUpon>(interactor) //(Entity entity)

		            if (boolean5 == False)
                        goto INSN_1849BF95E
                    endif

		            System.Boolean boolean6 = interactor.HasComponent<ProjectM.AttachedBuffer>(interactor) //(Entity entity)

		            if (boolean6 == False)
                        goto INSN_1849BF95E
                    endif

		            Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer = interactor.GetBuffer<ProjectM.AttachedBuffer>(interactor) //(Entity entity)

		            System.Int32 length = interactor.Length

		            if (length <= 0)
                        goto INSN_1849BF95E
                    endif

		            T item = interactor.Item
		              = .

		            System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpellTarget>()

		            if (boolean7 != False)

		                if ( != 0)

		                    if (boolean7 != False)

		                        [instruction error - managed method being called is null]

		                        if (boolean7 != False)
                                    goto INSN_1849BF962
                                endif
		                    endif
                            
		                    local4 += 1

		                    System.Int32 length2 = interactor.Length
		                else

		                    System.Boolean boolean8 = interactor.HasComponent<ProjectM.AttachedBuffer>(interactor) //(Entity entity)

		                    if (boolean8 != False)

		                        Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer2 = interactor.GetBuffer<ProjectM.AttachedBuffer>(interactor) //(Entity entity)

		                        System.Int32 length3 = interactor.Length

		                        if (length3 > 0)

		                            T item2 = interactor.Item
		                              = .

		                            System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.SpellTarget>()

		                            if (boolean9 != False)

		                                if ( != 0)

		                                    if (boolean9 != False)

		                                        [instruction error - managed method being called is null]

		                                        if (boolean9 != False)
                                                    goto INSN_1849BF962
                                                endif
		                                    endif
                                            
		                                    local4 += 1

		                                    System.Int32 length4 = interactor.Length
		                                endif
                                        
		                            else
		                            endif
                                    
		                            return True



	Generated Pseudocode:

	Declaring Type: ProjectM.ClientEventValidation
	static System.Boolean IsInteractingWithWorkstation(Unity.Entities.Entity interactor, Unity.Entities.Entity workstation, Unity.Entities.EntityManager entityManager)
		ulong local3 = 0

		System.Boolean boolean = .HasComponent<ProjectM.QueuedWorkstationCraftAction>(workstation) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Controller>()

		    if (boolean2 != False)

		        [instruction error - managed method being called is null]

		        if (boolean2 != False)
		            return True
		        endif
                

		        System.Boolean isInteractingWithInventory = ProjectM.ClientEventValidation.IsInteractingWithInventory()
		        return isInteractingWithInventory
		    endif
            
		    ulong local9 = 0
		    return local9


