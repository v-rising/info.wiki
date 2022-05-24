Type: ApplyAbsorbsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.AbsorbBuffSystem/ApplyAbsorbsJob
	System.Void Execute()
		ulong local1 = 0
		ulong local2 = 0

		if ( > local1)
		    ulong local3 = 0
		    ulong local4 = 0
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    Unity.Collections.NativeArray`1<ProjectM.AbsorbBuff> nativeArray = local3.GetNativeArray<ProjectM.AbsorbBuff>()

		    Unity.Collections.NativeArray`1<ProjectM.Buff> nativeArray2 = local3.GetNativeArray<ProjectM.Buff>()

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray3 = local3.GetNativeArray()

		    if (nativeArray3 > 0)
		        System.Void* local12 = nativeArray3.m_Buffer
		        ulong local13 = 0
		          = local2.

		        if ( > local13)
		            ulong local14 = 0

		            Unity.Collections.NativeArray`1<ProjectM.StatChangeEvent> nativeArray4 = local3.GetNativeArray<ProjectM.StatChangeEvent>()
		            ulong local18 = 0

		            if (nativeArray4 > 0)
		                System.Void* local19 = nativeArray4.m_Buffer
		                  = local13.
		                System.Int32 4 = 4

		                System.Boolean boolean = .HasFlag(4) //(StatChangeFlag flag)

		                if (boolean == False)

		                    if ( == 0)

		                        [instruction error - managed method being called is null]

		                        if (boolean == False)

		                            if (constant29 < local4)

		                                if (local4 == )

		                                    if (local4 == )
		                                    else

		                                        System.Single single = UnityEngine.Mathf.Min()
		                                    endif
                                            

		                                    if (constant30 <= local4)
                                                goto INSN_1806A20A5
                                            endif

		                                    INSN_1806A20A5:
		                                    local13.m_value = local21
		                                    local13. = local1

		                                    System.Boolean boolean2 = .HasComponent(local1) //(Entity entity)

		                                    if (boolean2 == False)
                                                goto INSN_1806A21DF
                                            endif

		                                    T item = .Item
		                                      = .

		                                    System.Boolean boolean3 = .HasComponent(local1) //(Entity entity)

		                                    if (boolean3 != False)
                                                goto INSN_1806A2130
                                            endif

		                                    INSN_1806A2130:

		                                    ProjectM.EntityOwner item2 = .Item
		                                    ProjectM.PrefabGUID absorbSCTType = this.AbsorbSCTType

		                                    Unity.Entities.Entity entity = ProjectM.ScrollingCombatTextMessage.Create()
		                                endif
                                        
		                                local18 += 1
		                                local13 += 40
		                            endif
                                    
		                        endif
                                

		                        if (local4 != )
                                    goto INSN_1806A2221
                                endif
		                        local13 += 1
		                        local14 += 32

		                        INSN_1806A2221:
		                    endif
                            
		                    local2. = nativeArray3

		                    if (local4 == )
                                goto INSN_1806A2273
                            endif

		                    ProjectM.Shared.DestroyUtility.DestroyWithReason()

		                    INSN_1806A2273:
		                     += 8
		                     += 24
		                    local2 += 12

		                    if (local4 == )
		                    endif
                            
		                    local2 += 1
		                    local3 += 32
		                endif
                        
		                return


