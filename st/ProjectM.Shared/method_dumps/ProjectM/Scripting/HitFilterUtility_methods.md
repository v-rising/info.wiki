Type: HitFilterUtility


	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.HitFilterUtility
	static System.Boolean Check(Unity.Entities.Entity contextEntity, ProjectM.TeamChecker& teamChecker, Unity.Entities.Entity entityHit, ProjectM.Scripting.HitFilter hitFilter, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health>& getHealth, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead>& getDead)
		System.Byte local6 = hitFilter.value__

		if (local6 != constant1)

		    [instruction error - managed method being called is null]

		    if (local6 != constant2)
		        ulong local8 = 0
		        return local8
		    endif
            

		    if (hitFilter != constant8)
                goto INSN_18189F4E5
            endif

		    INSN_18189F4E5:

		    System.Boolean boolean = .HasComponent(entityHit) //(Entity entity)

		    if (boolean == False)
                goto INSN_18189F528
            endif

		    System.Boolean boolean2 = .HasComponent(entityHit) //(Entity entity)
		    System.Boolean local11 = boolean2 == False

		    if ( != local11)
                goto INSN_18189F524
            endif

		    if (hitFilter == constant16)
                goto INSN_18189F528
            endif

		    if (local11 != False)
                goto INSN_18189F528
            endif

		    INSN_18189F524:

		    INSN_18189F528:
		    ulong local12 = 0

		    if (local12 == 0)
                goto INSN_18189F618
            endif
		    System.Byte local13 = hitFilter.value__

		    if (1 != 0)
                goto INSN_18189F58E
            endif

		    INSN_18189F58E:

		    System.Boolean boolean3 = teamChecker.HasTeam(contextEntity) //(Entity entity)

		    if (boolean3 == False)
                goto INSN_18189F5C3
            endif

		    System.Boolean isAllies = teamChecker.IsAllies(contextEntity, entityHit) //(Entity selfEntity, Entity targetEntity)

		    if (hitFilter != isAllies)
                goto INSN_18189F5BF
            endif

		    if (hitFilter == constant29)
                goto INSN_18189F616
            endif

		    if (isAllies != False)
                goto INSN_18189F616
            endif

		    INSN_18189F5BF:

		    INSN_18189F5C3:

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogError(string) //(Object message)

		    INSN_18189F616:
		    ulong local21 = 0

		    INSN_18189F618:
		    return local21



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.HitFilterUtility
	static System.Boolean Check(Unity.Entities.EntityManager entityManager, ProjectM.TeamCheckerMain teamChecker, Unity.Entities.Entity contextEntity, Unity.Entities.Entity entityHit, ProjectM.Scripting.HitFilter hitFilter)

		if (constant1 != 1)

		    [instruction error - managed method being called is null]

		    if (constant1 != 0)
		    else

		        if (constant1 == 4)
		        else

		            System.Boolean boolean = .HasComponent<ProjectM.Health>(entityHit) //(Entity entity)

		            if (boolean != False)

		                System.Boolean boolean2 = .HasComponent<ProjectM.Dead>(entityHit) //(Entity entity)
		                System.Boolean local9 = boolean2 == False

		                if ( == local9)

		                    if (constant1 != 0)

		                        if (local9 == False)
		                        endif
                                
		                    else
		                        ulong local10 = 0
		                    endif
                            

		                    if (local10 == 0)
                                goto INSN_18189F42C
                            endif
		                    Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = teamChecker._TeamsChecked

		                    if (1 != 0)
                                goto INSN_18189F321
                            endif

		                    INSN_18189F321:

		                    System.Boolean boolean3 = .HasComponent<ProjectM.Team>(contextEntity) //(Entity entity)

		                    if (boolean3 == False)
                                goto INSN_18189F376
                            endif

		                    System.Boolean boolean4 = .HasComponent<ProjectM.Team>(entityHit) //(Entity entity)

		                    if (boolean4 == False)
                                goto INSN_18189F3C3
                            endif

		                    System.Boolean isAllies = .IsAllies(contextEntity, entityHit) //(Entity selfEntity, Entity targetEntity)

		                    if (constant1 != isAllies)
                                goto INSN_18189F372
                            endif

		                    if (constant1 == 0)
                                goto INSN_18189F3C3
                            endif

		                    if (isAllies != False)
                                goto INSN_18189F3C3
                            endif

		                    INSN_18189F372:

		                    INSN_18189F376:

		                    System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, contextEntity) //(EntityManager entityManager, Entity entity)

		                    System.String string = System.String.Concat(debugName, " doesn't have a team component but the hit filter checks for allies or enemies.") //(String str0, String str1)

		                    UnityEngine.Debug.LogError(string) //(Object message)

		                    INSN_18189F3C3:
		                    ulong local22 = 0

		                    if (local22 == 0)
                                goto INSN_18189F42C
                            endif

		                    if (constant1 > 32)
                                goto INSN_18189F42A
                            endif

		                    System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Immaterial>()

		                    if (boolean5 == False)
                                goto INSN_18189F42A
                            endif

		                    System.Boolean boolean6 = ProjectM.ModifiableBool.op_Implicit()

		                    if (boolean6 == False)
                                goto INSN_18189F42A
                            endif

		                    INSN_18189F42A:

		                    INSN_18189F42C:
		                endif
                        
		                return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.HitFilterUtility
	static System.Boolean CheckHealth(Unity.Entities.ComponentDataFromEntity`1<ProjectM.Health>& getHealth, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead>& getDead, ProjectM.Scripting.HitFilter hitFilter, Unity.Entities.Entity entityHit)

		if (hitFilter != constant5)

		    System.Boolean boolean = getHealth.HasComponent(entityHit) //(Entity entity)

		    if (boolean == False)
                goto INSN_18189EDE2
            endif

		    System.Boolean boolean2 = getDead.HasComponent(entityHit) //(Entity entity)
		    System.Boolean local6 = boolean2 == False

		    if ( == local6)

		        if (hitFilter != constant10)

		            if (local6 == False)
		            endif
                    
		        else
		            ulong local7 = 0
		        endif
                
		        return local7



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.HitFilterUtility
	static System.Boolean CheckHealth(Unity.Entities.EntityManager entityManager, ProjectM.Scripting.HitFilter hitFilter, Unity.Entities.Entity entityHit)

		if (hitFilter != constant5)

		    System.Boolean boolean = .HasComponent<ProjectM.Health>(entityHit) //(Entity entity)

		    if (boolean == False)
                goto INSN_18189EEA7
            endif

		    System.Boolean boolean2 = .HasComponent<ProjectM.Dead>(entityHit) //(Entity entity)
		    System.Boolean local5 = boolean2 == False

		    if ( == local5)

		        if (hitFilter != constant12)

		            if (local5 == False)
		            endif
                    
		            return True
		        endif
                
		        ulong local6 = 0
		        return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.HitFilterUtility
	static System.Boolean CheckImmaterial(Unity.Entities.EntityManager entityManager, ProjectM.Scripting.HitFilter hitFilter, Unity.Entities.Entity entityHit)

		if (hitFilter <= constant4)

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Immaterial>()

		    if (boolean != False)

		        System.Boolean boolean2 = ProjectM.ModifiableBool.op_Implicit()

		        if (boolean2 != False)
		            ulong local7 = 0
		            return local7
		        endif
                
		        return True



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.HitFilterUtility
	static System.Boolean CheckTeam(ProjectM.TeamChecker& teamChecker, ProjectM.Scripting.HitFilter hitFilter, Unity.Entities.Entity contextEntity, Unity.Entities.Entity entityHit)
		System.Byte local4 = hitFilter.value__

		if (1 == 0)
		else

		    System.Boolean boolean = teamChecker.HasTeam(contextEntity) //(Entity entity)

		    if (boolean != False)

		        System.Boolean isAllies = teamChecker.IsAllies(contextEntity, entityHit) //(Entity selfEntity, Entity targetEntity)

		        if (hitFilter == isAllies)

		            if (hitFilter != constant9)

		                if (isAllies == False)
		                endif
                        
		            else

		                System.String string = System.String.Format("{0} doesn't have a team component but the hit filter checks for allies or enemies.", boolean) //(String format, Object arg0)

		                UnityEngine.Debug.LogError(string) //(Object message)
		            endif
                    
		            ulong local12 = 0
		        endif
                
		        return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.Scripting.HitFilterUtility
	static System.Boolean CheckTeam(Unity.Entities.EntityManager entityManager, ProjectM.TeamCheckerMain teamChecker, ProjectM.Scripting.HitFilter hitFilter, Unity.Entities.Entity contextEntity, Unity.Entities.Entity entityHit)
		System.Byte local5 = hitFilter.value__

		if (1 == 0)
		else

		    System.Boolean boolean = .HasComponent<ProjectM.Team>(contextEntity) //(Entity entity)

		    if (boolean != False)

		        System.Boolean boolean2 = .HasComponent<ProjectM.Team>()

		        if (boolean2 == False)
                    goto INSN_18189F19F
                endif

		        System.Boolean isAllies = teamChecker.IsAllies()

		        if (hitFilter == isAllies)

		            if (hitFilter != constant16)

		                if (isAllies == False)
		                endif
                        
		            else

		                System.String debugName = UnsafeEntityManagerUtility.GetDebugName()

		                System.String string = System.String.Concat(debugName, " doesn't have a team component but the hit filter checks for allies or enemies.") //(String str0, String str1)

		                UnityEngine.Debug.LogError(string) //(Object message)
		            endif
                    
		            ulong local15 = 0
		        endif
                
		        return local15


