Type: ApplyWeakenJob


	Generated Pseudocode:

	Declaring Type: ProjectM.WeakenBuffSystem/ApplyWeakenJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0

		if ( > local1)
		    ulong local3 = 0
		    ulong local4 = 0
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.WeakenBuff> weakenBuffType = this.WeakenBuffType

		    Unity.Collections.NativeArray`1<ProjectM.WeakenBuff> nativeArray = local3.GetNativeArray<ProjectM.WeakenBuff>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)
		    Unity.Entities.ComponentTypeHandle`1<ProjectM.Buff> buffType = this.BuffType

		    Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray2 = local3.GetNativeArray<ProjectM.Buff>(local1) //(ComponentTypeHandle`1 chunkComponentTypeHandle)

		    if (nativeArray2 > 0)
		        ulong local11 = 0

		        if ( > local11)
		            ulong local12 = 0
		            Unity.Entities.ComponentTypeHandle`1<ProjectM.StatChangeEvent> healthChangeEventType = this.HealthChangeEventType

		            Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> nativeArray3 = local8.GetNativeArray<ProjectM.StatChangeEvent>()

		            if (nativeArray3 > 0)
		                System.Void* local17 = nativeArray3.m_Buffer
		                  = .
		                System.Int32 4 = 4

		                System.Boolean boolean = .HasFlag(4) //(StatChangeFlag flag)

		                if (boolean == False)

		                    if ( == 0)

		                        System.Boolean boolean2 = .HasComponent(local1) //(Entity entity)

		                        if (boolean2 != False)

		                            ProjectM.EntityOwner item = .Item

		                            [instruction error - managed method being called is null]

		                            if (item == 0)

		                                if (constant38 <= local4)

		                                    System.Single single = UnityEngine.Mathf.Max(1, 0.009999999776482582) //(Single a, Single b)
		                                    local16. = local19
		                                    local16. = local1
		                                endif
                                        

		                                if (constant38 == local4)
		                                endif
                                        
		                                local11 += 1
		                                local12 += 32
		                            endif
                                    
		                            local8. = constant22

		                            if (local11 == )
		                            endif
                                    
		                            local2 += 1
		                            local3 += 32
		                        endif
                                
		                        return


