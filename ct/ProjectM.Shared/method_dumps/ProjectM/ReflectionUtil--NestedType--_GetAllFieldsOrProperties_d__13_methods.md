Type: <GetAllFieldsOrProperties>d__13


	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		ulong local3 = 0
		this.<>1__state = <>1__state

		System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId
		this.<>l__initialThreadId = currentManagedThreadId
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state
		ulong local2 = 0

		if (<>1__state != 0)

		    if (<>1__state != 0)

		        if (<>1__state == 1)
		            this.<>1__state = 4294967295
		        else
		            this.<>1__state = 4294967295
		        else
		            System.Reflection.BindingFlags bindingFlags = this.bindingFlags
		            System.Object object = this.obj
		            this.<>1__state = 4294967295

		            System.Collections.IEnumerable allFields = ProjectM.ReflectionUtil.GetAllFields(object, bindingFlags) //(Object obj, BindingFlags bindingFlags)

		            System.Collections.Generic.IEnumerable`1<System.Object> iEnumerable = System.Linq.Enumerable.Cast<System.Object>(allFields) //(IEnumerable source)

		            System.Object[] objectArray = System.Linq.Enumerable.ToArray<System.Object>(iEnumerable) //(IEnumerable`1 source)
		            this.<fields>5__2 = objectArray
		            System.Reflection.BindingFlags bindingFlags2 = this.bindingFlags
		            System.Object object2 = this.obj

		            System.Collections.IEnumerable allProperties = ProjectM.ReflectionUtil.GetAllProperties(object2, bindingFlags2) //(Object obj, BindingFlags bindingFlags)

		            System.Collections.Generic.IEnumerable`1<System.Object> iEnumerable2 = System.Linq.Enumerable.Cast<System.Object>(allProperties) //(IEnumerable source)

		            System.Object[] objectArray2 = System.Linq.Enumerable.ToArray<System.Object>(iEnumerable2) //(IEnumerable`1 source)
		            this.<properties>5__3 = objectArray2
		            System.Object[] <fields>5__2 = this.<fields>5__2

		            if (<fields>5__2 == 0)
                        goto INSN_181F4020D
                    endif

		            if (<fields>5__2.Length == local2)
                        goto INSN_181F4020D
                    endif
		            this.<i>5__4 = local2
		        endif
                

		        if (local2 >= <fields>5__2.Length)
                    goto INSN_181F4020D
                endif
		        System.Object object3 = <fields>5__2[local2]
		        this.<>2__current = object3
		        System.Int64 local21 = 1
		        this.<>1__state = 1
		        return local21

		        INSN_181F4020D:
		        System.Object[] <properties>5__3 = this.<properties>5__3

		        if (<properties>5__3 == 0)
                    goto INSN_181F40255
                endif

		        if (<properties>5__3.Length == constant17)
                    goto INSN_181F40255
                endif
		        this.<i>5__4 = 0
		    endif
            
		    System.Int32 length = <properties>5__3.Length

		    if (constant17 >= length)
                goto INSN_181F40255
            endif
		    System.Object object4 = <properties>5__3[]
		    this.<>2__current = object4
		    System.Int64 local25 = 1
		    this.<>1__state = 2
		    return local25
		endif
        
		ulong local26 = 0
		return local26
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13
	System.Collections.Generic.IEnumerator`1<System.Object> System.Collections.Generic.IEnumerable<System.Object>.GetEnumerator()

		if (this.<>1__state == -2)
		    System.Int32 <>l__initialThreadId = this.<>l__initialThreadId
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (<>l__initialThreadId == currentManagedThreadId)
		        this.<>1__state = 0
		    else
		        ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13()

		        enumeratorInstance.System.IDisposable.Dispose()
		        ulong local6 = 0
		        enumeratorInstance.<>1__state = 0

		        System.Int32 currentManagedThreadId2 = System.Environment.CurrentManagedThreadId
		        enumeratorInstance.<>l__initialThreadId = currentManagedThreadId2
		    endif
            
		    System.Object <>3__obj = this.<>3__obj
		    enumeratorInstance.obj = <>3__obj
		    System.Reflection.BindingFlags <>3__bindingFlags = this.<>3__bindingFlags
		    enumeratorInstance.bindingFlags = <>3__bindingFlags
		    return enumeratorInstance
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()

		if (this.<>1__state == -2)
		    System.Int32 <>l__initialThreadId = this.<>l__initialThreadId
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (<>l__initialThreadId == currentManagedThreadId)
		        this.<>1__state = 0
		    else
		        ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13()

		        enumeratorInstance.System.IDisposable.Dispose()
		        ulong local6 = 0
		        enumeratorInstance.<>1__state = 0

		        System.Int32 currentManagedThreadId2 = System.Environment.CurrentManagedThreadId
		        enumeratorInstance.<>l__initialThreadId = currentManagedThreadId2
		    endif
            
		    System.Object <>3__obj = this.<>3__obj
		    enumeratorInstance.obj = <>3__obj
		    System.Reflection.BindingFlags <>3__bindingFlags = this.<>3__bindingFlags
		    enumeratorInstance.bindingFlags = <>3__bindingFlags
		    return enumeratorInstance
		    throw new System.NullReferenceException()


