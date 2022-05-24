Type: <GetAllTypesWithAttributeAsEnumerable>d__3


	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		ulong local3 = 0
		this.<>1__state = <>1__state

		System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId
		this.<>l__initialThreadId = currentManagedThreadId
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state

		if (<>1__state == 0)
		    this.<>1__state = 4294967295
		    System.Reflection.Assembly assembly = this.assembly

		    System.Type[] types = assembly.GetTypes()
		    this.<>7__wrap1 = types
		    this.<>7__wrap2 = 0
		else

		    if (<>1__state == 1)
		        this.<>1__state = 4294967295
		        System.Int32 <>7__wrap2 = this.<>7__wrap2
		    endif
            
		    System.Type[] <>7__wrap1 = this.<>7__wrap1
		    System.Int32 length = <>7__wrap1.Length

		    if (<>7__wrap2 < length)
		        System.Type type = <>7__wrap1[<>7__wrap2]
		        System.Type attribute = this.attribute

		        System.Type type2 = attribute.GetType()

		        System.Object[] customAttributes = type.GetCustomAttributes(type2, True) //(Type attributeType, Boolean inherit)

		        if (customAttributes.Length != 0)
		            this.<>2__current = type
		            this.<>1__state = 1
		            return True
		        endif
                
		        this.<>7__wrap1 = 0
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3
	System.Type System.Collections.Generic.IEnumerator<System.Type>.get_Current()
		System.Type <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3
	System.Object System.Collections.IEnumerator.get_Current()
		System.Type <>2__current = this.<>2__current
		return <>2__current



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3
	System.Collections.Generic.IEnumerator`1<System.Type> System.Collections.Generic.IEnumerable<System.Type>.GetEnumerator()

		if (this.<>1__state == -2)
		    System.Int32 <>l__initialThreadId = this.<>l__initialThreadId
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (<>l__initialThreadId == currentManagedThreadId)
		        this.<>1__state = 0
		    else
		        ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3()

		        enumeratorInstance.System.IDisposable.Dispose()
		        ulong local6 = 0
		        enumeratorInstance.<>1__state = 0

		        System.Int32 currentManagedThreadId2 = System.Environment.CurrentManagedThreadId
		        enumeratorInstance.<>l__initialThreadId = currentManagedThreadId2
		    endif
            
		    System.Reflection.Assembly <>3__assembly = this.<>3__assembly
		    enumeratorInstance.assembly = <>3__assembly
		    System.Type <>3__attribute = this.<>3__attribute
		    enumeratorInstance.attribute = <>3__attribute
		    return enumeratorInstance
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()

		if (this.<>1__state == -2)
		    System.Int32 <>l__initialThreadId = this.<>l__initialThreadId
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (<>l__initialThreadId == currentManagedThreadId)
		        this.<>1__state = 0
		    else
		        ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3()

		        enumeratorInstance.System.IDisposable.Dispose()
		        ulong local6 = 0
		        enumeratorInstance.<>1__state = 0

		        System.Int32 currentManagedThreadId2 = System.Environment.CurrentManagedThreadId
		        enumeratorInstance.<>l__initialThreadId = currentManagedThreadId2
		    endif
            
		    System.Reflection.Assembly <>3__assembly = this.<>3__assembly
		    enumeratorInstance.assembly = <>3__assembly
		    System.Type <>3__attribute = this.<>3__attribute
		    enumeratorInstance.attribute = <>3__attribute
		    return enumeratorInstance
		    throw new System.NullReferenceException()


