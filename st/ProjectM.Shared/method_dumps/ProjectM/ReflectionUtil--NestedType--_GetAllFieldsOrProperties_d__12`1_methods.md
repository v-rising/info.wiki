Type: <GetAllFieldsOrProperties>d__12`1


	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		ulong local3 = 0
		this.<>1__state = <>1__state

		System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId
		this.obj = currentManagedThreadId
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1
	System.Boolean MoveNext()
		ulong local1 = 0
		System.Int32 <>1__state = this.<>1__state

		if (<>1__state != 0)

		    if (<>1__state != 0)

		        if (<>1__state == 1)
		              = this.
		            this.<>1__state = 4294967295
		        else
		              = this.
		            this.<>1__state = 4294967295
		        else
		            this.<>1__state = 4294967295

		            System.Collections.Generic.IEnumerable`1<T> allFields = ProjectM.ReflectionUtil.GetAllFields()

		            TSource[] tSourceArray = System.Linq.Enumerable.ToArray(allFields) //(IEnumerable`1 source)
		            this.<properties>5__3 = tSourceArray

		            System.Collections.Generic.IEnumerable`1<T> allProperties = ProjectM.ReflectionUtil.GetAllProperties()

		            TSource[] tSourceArray2 = System.Linq.Enumerable.ToArray(allProperties) //(IEnumerable`1 source)
		            this.<i>5__4 = tSourceArray2
		            T[] <properties>5__3 = this.<properties>5__3

		            if (<properties>5__3 == 0)
                        goto INSN_1823711D1
                    endif

		            if (<properties>5__3.Length == local1)
                        goto INSN_1823711D1
                    endif
		            this. = local1
		        endif
                

		        if (local1 >= <properties>5__3.Length)
                    goto INSN_1823711D1
                endif
		        T t = <properties>5__3[local1]
		        this.<i>5__4 = t
		        System.Int64 local15 = 1
		        this.<>1__state = 1
		        return local15

		        INSN_1823711D1:
		        System.Int32 <i>5__4 = this.<i>5__4

		        if (<i>5__4 == 0)
                    goto INSN_18237121E
                endif

		        if ( == constant21)
                    goto INSN_18237121E
                endif
		        this. = 0
		    endif
            
		      = <i>5__4.

		    if (constant21 >= local15)
                goto INSN_18237121E
            endif
		    this.<i>5__4 = <i>5__4
		    System.Int64 local17 = 1
		    this.<>1__state = 2
		    return local17
		endif
        
		ulong local18 = 0
		return local18
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1
	T System.Collections.Generic.IEnumerator<T>.get_Current()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1
	System.Object System.Collections.IEnumerator.get_Current()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1
	System.Collections.Generic.IEnumerator`1<T> System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		if ( == 0xFFFFFFFFFFFFFFFE)
		    System.Object object = this.obj
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (object == currentManagedThreadId)
		        this.<>1__state = 0
		    else
		        ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1<T> enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1<T>()
		        ulong local5 = 0

		        enumeratorInstance..ctor(local5) //(Int32 )
		    endif
            
		    System.Reflection.BindingFlags bindingFlags = this.bindingFlags
		    enumeratorInstance.<>3__obj = bindingFlags
		      = this.
		    enumeratorInstance.<fields>5__2 = constant11
		    return enumeratorInstance
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__12`1
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()

		base.Dispose()
		return constant4
		throw new System.NullReferenceException()


