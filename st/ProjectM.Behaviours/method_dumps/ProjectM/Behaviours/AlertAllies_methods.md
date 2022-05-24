Type: AlertAllies


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.AlertAllies
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local4 = 0

		T item = .Item
		  = .
		  = .
		  = .
		  = .
		ulong local6 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (item == 0)

		    T item2 = local6.Item
		      = .

		    T item3 = .Item
		      = .

		    [instruction error - managed method being called is null]

		    ProjectM.Faction item4 = .Item

		    T item5 = .Item
		    Unity.Entities.Entity subject = context.Subject
		      = .

		    System.Boolean boolean = .HasComponent(subject) //(Entity entity)

		    if (boolean != False)

		        T item6 = .Item
		        ulong local20 = 0
		          = .

		        Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = .OverlappingCircle()

		        System.Int32 length = .Length

		        if (length > 0)

		            T item7 = .Item
		            Unity.Entities.Entity subject2 = context.Subject

		            [instruction error - managed method being called is null]

		            if (item7 == 0)

		                System.Boolean boolean2 = .HasComponent(subject2) //(Entity entity)

		                if (boolean2 != False)

		                    Unity.Entities.DynamicBuffer`1<T> item8 = .Item

		                    System.Boolean boolean3 = ProjectM.AggroUtility.Contains()

		                    if (boolean3 == False)

		                        System.Boolean boolean4 = .HasComponent()

		                        if (boolean4 != False)

		                            ProjectM.Team item9 = .Item
		                              = item9.

		                            ProjectM.Team item10 = .Item
		                              = item10.

		                            [instruction error - managed method being called is null]
		                            ProjectM.ModifiableNetworkedEntity local35 = item10.Value

		                            ProjectM.Faction item11 = .Item

		                            System.Boolean boolean5 = ProjectM.TeamCheckerFunctions`1.HasUnitRelation()

		                            if (boolean5 != False)

		                                T item12 = .Item
		                                  = .

		                                System.Boolean boolean6 = ProjectM.Behaviours.BehaviourTreeUtility.LineOfSight()

		                                if (boolean6 != False)
		                                    Unity.Collections.NativeArray`1<Unity.Mathematics.Random> randoms = jobData.Randoms
		                                    randoms.m_Buffer = boolean6

		                                    Unity.Entities.Entity entity = .CreateEntity()
		                                endif
                                        
		                                local20 += 1

		                                System.Int32 length2 = .Length
		                                ulong local52 = 0
		                                return local52
		                            endif
                                    
		                        endif
                                
		                    endif
                            
		                    ulong local56 = 0
		                    return local56


