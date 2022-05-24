Type: TrySetEntityToClosestWithRelation


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.TrySetEntityToClosestWithRelation
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local4 = 0
		ulong local5 = 0

		T item = .Item
		  = .

		[instruction error - managed method being called is null]

		System.Boolean boolean = .TryGetValue(item, local5) //(TKey key, TValue& item)

		if (boolean != False)

		    T item2 = .Item
		      = .

		    T item3 = .Item
		      = .

		    T item4 = .Item

		    Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircleSortedClosestFirst()

		    System.Int32 length = .Length

		    if (length > 0)

		        T item5 = .Item
		        Unity.Entities.Entity subject = context.Subject

		        [instruction error - managed method being called is null]

		        if (item5 == 0)

		            System.Boolean boolean2 = .HasComponent(subject) //(Entity entity)

		            if (boolean2 != False)

		                ProjectM.FactionReference item6 = .Item
		                  = item6.

		                [instruction error - managed method being called is null]
		                ProjectM.ModifiablePrefabGUID local25 = item6.FactionGuid

		                System.Boolean boolean3 = .TryGetValue(local25, local5) //(TKey key, TValue& item)

		                if (boolean3 != False)

		                    T item7 = .Item
		                      = .

		                    System.Boolean boolean4 = ProjectM.TeamCheckerFunctions`1.HasUnitRelation()

		                    if (boolean4 != False)

		                        T item8 = .Item

		                        if (this.RequireLineOfSight == False)
                                    goto INSN_18228250F
                                endif
		                          = .

		                        System.Boolean boolean5 = ProjectM.Behaviours.BehaviourTreeUtility.LineOfSight()

		                        if (boolean5 != False)
                                    goto INSN_18228250F
                                endif
		                    endif
                            
		                    local5 += 1

		                    System.Int32 length2 = .Length
		                endif
                        
		                return 1

		                INSN_18228250F:

		                context.WriteToBlackboard<Unity.Entities.Entity>()


