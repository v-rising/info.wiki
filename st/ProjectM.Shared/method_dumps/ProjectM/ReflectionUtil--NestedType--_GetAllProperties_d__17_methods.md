Type: <GetAllProperties>d__17


	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__17
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		ulong local3 = 0
		this.<>1__state = <>1__state

		System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId
		this.<>l__initialThreadId = currentManagedThreadId
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__17
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__17
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state

		if (<>1__state == 0)
		    this.<>1__state = 4294967295
		    System.Object object = this.obj

		    System.Type type = object.GetType()
		    System.Reflection.BindingFlags bindingFlags = this.bindingFlags

		    System.Reflection.PropertyInfo[] properties = type.GetProperties(bindingFlags) //(BindingFlags bindingAttr)
		    this.<properties>5__2 = properties
		    System.Reflection.PropertyInfo[] <properties>5__2 = this.<properties>5__2

		    if (<properties>5__2 == 0)
                goto INSN_1808C18EF
            endif

		    if (<properties>5__2.Length == 0)
                goto INSN_1808C18EF
            endif
		    ulong local8 = 0
		    this.<i>5__3 = local8
		else

		    if (<>1__state == 1)
		        System.Int32 <i>5__3 = this.<i>5__3
		        this.<>1__state = 4294967295
		        System.Reflection.PropertyInfo[] <properties>5__22 = this.<properties>5__2
		    endif
            

		    if (<i>5__3 < <properties>5__22.Length)
		        System.Reflection.PropertyInfo propertyInfo = <properties>5__22[<i>5__3]

		        System.Object value = propertyInfo.GetValue()
		        this.<>2__current = value
		        this.<>1__state = 1
		        return True
		    endif
            
		    ulong local15 = 0
		    return local15
		    throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__17
	System.Object System.Collections.Generic.IEnumerator<System.Object>.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__17
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__17
	System.Object System.Collections.IEnumerator.get_Current()
		System.Object <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__17
	System.Collections.Generic.IEnumerator`1<System.Object> System.Collections.Generic.IEnumerable<System.Object>.GetEnumerator()

		if (this.<>1__state == -2)
		    System.Int32 <>l__initialThreadId = this.<>l__initialThreadId
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (<>l__initialThreadId == currentManagedThreadId)
		        this.<>1__state = 0
		    else
		        ProjectM.ReflectionUtil/<GetAllProperties>d__17 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllProperties>d__17()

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

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__17
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()

		if (this.<>1__state == -2)
		    System.Int32 <>l__initialThreadId = this.<>l__initialThreadId
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (<>l__initialThreadId == currentManagedThreadId)
		        this.<>1__state = 0
		    else
		        ProjectM.ReflectionUtil/<GetAllProperties>d__17 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllProperties>d__17()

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


