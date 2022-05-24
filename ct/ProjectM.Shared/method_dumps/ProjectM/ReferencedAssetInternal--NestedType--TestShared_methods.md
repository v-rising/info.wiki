Type: TestShared


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedAssetInternal/TestShared
	static System.Void IterateEnumerable(ProjectM.ReferencedAssetAssemblyDataCache/IReferencedAssetData tester, ProjectM.ReferencedAssetInternal/ReferenceTester testData, System.Boolean allowNullReference, System.Object enumerableFieldValue, System.Action`2<ProjectM.ReferencedAssetInternal/ReferenceTester,System.Object> testElement)
		ulong local7 = 0

		if (enumerableFieldValue == 0)
		else

		    if (IEnumerator == 0)
                goto INSN_181F3FAA6
            endif
		endif
        

		System.Boolean isUnityValueNull = ProjectM.UnityReflectionUtilities.IsUnityValueNull()

		if (isUnityValueNull != False)
            goto INSN_181F3FA5D
        endif
		ulong local11 = 0

		if (isUnityValueNull == False)
            goto INSN_181F3FA1C
        endif
		System.Collections.Generic.Stack`1<ProjectM.ReferencedAssetInternal/CallstackElement> callStack = testData.CallStack

		callStack.Push()
		ulong local18 = 0

		System.Boolean isUnityValueNull2 = ProjectM.UnityReflectionUtilities.IsUnityValueNull(isUnityValueNull) //(Object value)

		if (isUnityValueNull2 == False)

		    .Invoke(testData, isUnityValueNull) //(T1 arg1, T2 arg2)
		    local11 += 1
		    local7 += 1
		else

		    if ( == 0)

		        testData.CreateIssue()
		    endif
            
		    local11 += 1
		    local7 += 1
		endif
        

		T t = .Pop()

		if (local16 != 0)
            goto INSN_181F3FA76
        endif

		if (local7 != 0)
		endwhile
        
		goto INSN_181F3FA8F
        
		System.Int32 -1 = 4294967295

		if ( == 103)

		    INSN_181F3FA1C:

		    if (-1 == 0)
                goto INSN_181F3FA58
            endif

		    INSN_181F3FA58:

		    if (local16 != 0)
                goto INSN_181F3FA95
            endif

		    INSN_181F3FA5D:
		    return
		    throw new System.NullReferenceException()

		    INSN_181F3FA76:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_181F3FA8F:
		    throw new System.NullReferenceException()

		    INSN_181F3FA95:

		    INSN_181F3FAA6:


