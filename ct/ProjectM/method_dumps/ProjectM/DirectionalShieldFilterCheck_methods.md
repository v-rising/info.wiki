Type: DirectionalShieldFilterCheck


	Generated Pseudocode:

	Declaring Type: ProjectM.DirectionalShieldFilterCheck
	static ProjectM.DirectionalShieldFilterCheck Create(Unity.Entities.ComponentSystemBase systemBase, Unity.Collections.NativeList`1<Unity.Entities.Entity> cachedCheckedTeams)
		System.Int64 local2 = 1

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityOwner> local3 = .GetComponentDataFromEntity<ProjectM.EntityOwner>()
		System.Int64 local4 = 1
		Unity.Entities.LookupCache local5 = local3.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Projectile> local7 = .GetComponentDataFromEntity<ProjectM.Projectile>()
		ulong local8 = 0
		Unity.Entities.LookupCache local9 = local7.m_Cache

		ProjectM.TeamChecker local12 = ProjectM.TeamChecker.Create()
		System.Int64 local13 = 2
		System.Int32 local14 = local12._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.DirectionalShieldFilterCheck
	System.Boolean CheckFilter(ProjectM.DirectionalShieldFilter filter, Unity.Entities.Entity self, Unity.Entities.Entity target, ProjectM.SpellFilterEnum spellType)

		[instruction error - managed method being called is null]

		if ( == 0)

		    if (filter != 0)

		        System.Boolean boolean = this.HasComponent(self) //(Entity entity)

		        if (boolean != False)

		            ProjectM.EntityOwner item = this.Item

		            System.Boolean boolean2 = .HasTeam()

		            if (boolean2 != False)

		                ProjectM.EntityOwner item2 = this.Item
		            else

		                System.Boolean boolean3 = .HasTeam(self) //(Entity entity)

		                if (boolean3 == False)
                            goto INSN_1824303E5
                        endif
		            endif
                    

		            System.Boolean boolean4 = this.HasComponent(target) //(Entity entity)

		            if (boolean4 == False)
                        goto INSN_182430396
                    endif

		            ProjectM.EntityOwner item3 = this.Item

		            System.Boolean boolean5 = .HasTeam()

		            if (boolean5 == False)
                        goto INSN_182430396
                    endif

		            ProjectM.EntityOwner item4 = this.Item

		            INSN_182430396:

		            System.Boolean boolean6 = .HasTeam()

		            if (boolean6 == False)
                        goto INSN_1824303E5
                    endif

		            System.Boolean isAllies = .IsAllies()
		            System.Boolean local22 = isAllies == False

		            if (isAllies == False)
                        goto INSN_1824303C9
                    endif

		            if (filter == 2)
                        goto INSN_1824303E5
                    endif

		            INSN_1824303C9:

		            if (local22 == False)
                        goto INSN_1824303D2
                    endif

		            if (filter == 1)
                        goto INSN_1824303E5
                    endif
		        endif
                

		        if (filter == 0xFFFFFFFFFFFFFFFF)
                    goto INSN_1824303E1
                endif

		        if ( == filter)
                    goto INSN_1824303E5
                endif

		        INSN_1824303E1:
		    else
		        ulong local23 = 0
		    endif
            
		    return local23


