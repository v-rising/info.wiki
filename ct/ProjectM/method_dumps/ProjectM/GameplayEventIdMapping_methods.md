Type: GameplayEventIdMapping


	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayEventIdMapping
	static System.Boolean Check(Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> buffer, System.Int32 eventIdIndex, System.Int32 eventIdCount, ProjectM.GameplayEventId eventId, System.Double serverTime, System.Boolean markUsed)
		ulong local6 = 0

		System.Int32 length = buffer.Length

		if (eventIdIndex < length)
		    eventIdCount = eventIdIndex

		    T item = .Item
		      = .

		    if (eventIdIndex < )
		        eventIdCount = eventIdIndex

		        T item2 = .Item
		          = .

		        if (constant10 == 0)
		        endif
                

		        System.Boolean boolean = .Compare(eventId) //(GameplayEventId other)

		        if (boolean != False)
                    goto INSN_18226E0CB
                endif
		        eventIdIndex += 1
		    endif
            
		    ulong local14 = 0
		    return local14

		    INSN_18226E0CB:

		    if (constant20 == 0)
                goto INSN_18226E104
            endif

		    if (constant23 == 0)
                goto INSN_18226E0EA
            endif

		    if (eventIdCount >= constant23)
                goto INSN_18226E09C
            endif

		    INSN_18226E0EA:
		    ulong local15 = 0

		    if (constant25 <= local15)
                goto INSN_18226E104
            endif

		    if (constant25 > local15)
                goto INSN_18226E09C
            endif

		    INSN_18226E104:

		    if ( == 0)
                goto INSN_18226E128
            endif

		    ProjectM.GameplayEventIdMapping.MarkUsed()

		    INSN_18226E128:



	Generated Pseudocode:

	Declaring Type: ProjectM.GameplayEventIdMapping
	static System.Void MarkUsed(Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> buffer, System.Int32 eventIdIndex, System.Double serverTime)

		T item = .Item
		  = .
		item += 1

		buffer.set_Item()
		return


