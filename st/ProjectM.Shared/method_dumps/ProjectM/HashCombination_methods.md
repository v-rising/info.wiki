Type: HashCombination


	Generated Pseudocode:

	Declaring Type: ProjectM.HashCombination
	static System.Int32 CombineHash(System.Int32 hash1, System.Int32 hash2)
		System.Int64 local2 =  * 31
		local2 += hash2
		return local2



	Generated Pseudocode:

	Declaring Type: ProjectM.HashCombination
	static System.Int32 CombineHash(System.Int32 hash1, System.Int32 hash2, System.Int32 hash3)
		System.Int64 local3 =  * 31
		local3 += hash2
		System.Int64 local4 = local3 * 31
		local4 += hash3
		return local4



	Generated Pseudocode:

	Declaring Type: ProjectM.HashCombination
	static System.Int32 CombineHash(System.Int32 hash1, System.Int32 hash2, System.Int32 hash3, System.Int32 hash4)
		System.Int64 local4 =  * 31
		local4 += hash2
		System.Int64 local5 = local4 * 31
		local5 += hash3
		System.Int64 local6 = local5 * 31
		local6 += hash4
		return local6



	Generated Pseudocode:

	Declaring Type: ProjectM.HashCombination
	static System.Int32 CombineHash(System.Int32 hash1, System.Int32 hash2, System.Int32 hash3, System.Int32 hash4, System.Int32 hash5)
		System.Int64 local5 =  * 31
		local5 += hash2
		System.Int64 local6 = local5 * 31
		local6 += hash3
		System.Int64 local7 = local6 * 31
		local7 += hash4
		System.Int64 local8 = local7 * 31
		return local8



	Generated Pseudocode:

	Declaring Type: ProjectM.HashCombination
	static System.Int32 CombineHash(System.Int32 hash1, System.Int32 hash2, System.Int32 hash3, System.Int32 hash4, System.Int32 hash5, System.Int32 hash6)
		System.Int64 local6 = hash1 * 31
		local6 += hash2
		System.Int64 local7 = local6 * 31
		local7 += hash3
		System.Int64 local8 = local7 * 31
		local8 += hash4
		System.Int64 local9 = local8 * 31
		 += 2202660689
		System.Int64 local10 = local9 * 31
		 += local10
		return constant5



	Generated Pseudocode:

	Declaring Type: ProjectM.HashCombination
	static System.Int32 GetAndCombineHash(T1& value1, T2& value2)

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		System.Int64 local7 = constant4 * 31
		 += local7
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.HashCombination
	static System.Int32 GetAndCombineHash(T1& value1, T2& value2, T3& value3, T4& value4, T5& value5)

		[instruction error - managed method being called is null]
		  = .

		System.Int32 hashCode = value1.GetHashCode()
		  = .

		System.Int32 hashCode2 = value1.GetHashCode()
		  = .

		System.Int32 hashCode3 = value1.GetHashCode()
		  = .

		System.Int32 hashCode4 = value1.GetHashCode()
		System.Int64 local15 = value1 * 31
		local15 += hashCode
		System.Int64 local16 = local15 * 31
		local16 += hashCode2
		System.Int64 local17 = local16 * 31
		local17 += hashCode3
		System.Int64 local18 = local17 * 31
		hashCode4 += local18
		return hashCode4



	Generated Pseudocode:

	Declaring Type: ProjectM.HashCombination
	static System.Int32 EnumerableHash(System.Collections.Generic.IEnumerable`1<T> enumerable)
		ulong local2 = 0

		if (enumerable != 0)
		    System.Int64 local3 = 17

		    if ( == 1)
		    endif
            

		    if (local2 < enumerable)
		        local2 += local2

		        if ( == IEnumerator)
                    goto INSN_180E9DD6B
                endif
		        local2 += 1
		    endif
            
		    ulong local6 = 0

		    if (IEnumerator == 0)
                goto INSN_180E9DD9C
            endif

		    if ( != 1)
                goto INSN_180E9DCF3
            endif

		    INSN_180E9DCF3:

		    if (local2 >= local6)
                goto INSN_180E9DD27
            endif
		    local2 += local2

		    if ( == null)
                goto INSN_180E9DD85
            endif
		    local2 += 1

		    INSN_180E9DD27:
		      = local2.

		    System.Int32 hashCode = local2.GetHashCode()
		    System.Int64 local9 = local3 * 31
		    local9 += hashCode
		endwhile
        
		goto INSN_180E9DE5A
        
		 += 0
		hashCode += 312
		hashCode += 

		INSN_180E9DD85:
		 += 0
		hashCode += 312
		hashCode += IEnumerator

		INSN_180E9DD9C:
		ulong local11 = 0

		if (local5 == 0)
            goto INSN_180E9DE0D
        endif

		if (local11 >= local12)
            goto INSN_180E9DDF6
        endif
		local11 += local11
		local11 += 1

		INSN_180E9DDF6:
		  = local11.

		INSN_180E9DE0D:

		if (local10 != 0)
            goto INSN_180E9DE60
        endif
		local5 += local5
		local11 += 312
		local11 += constant17
		return local9
		endif
    
		ulong local14 = 0
		return local14
		throw new System.NullReferenceException()

		INSN_180E9DE5A:
		throw new System.NullReferenceException()

		INSN_180E9DE60:


