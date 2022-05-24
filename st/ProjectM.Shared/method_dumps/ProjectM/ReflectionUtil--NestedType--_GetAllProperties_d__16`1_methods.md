Type: <GetAllProperties>d__16`1


	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__16`1
	System.Void .ctor(System.Int32 <>1__state)

		this.System.IDisposable.Dispose()
		ulong local3 = 0
		this.<>1__state = <>1__state

		System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId
		this.obj = currentManagedThreadId
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__16`1
	System.Void System.IDisposable.Dispose()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__16`1
	System.Boolean MoveNext()
		System.Int32 <>1__state = this.<>1__state

		if (<>1__state == 0)
		    System.Object <>3__obj = this.<>3__obj
		    this.<>1__state = 4294967295

		    System.Type type = <>3__obj.GetType()

		    System.Reflection.PropertyInfo[] properties = type.GetProperties()
		    this.<i>5__3 = properties
		    System.Int32 <i>5__3 = this.<i>5__3

		    if (<i>5__3 == 0)
                goto INSN_1823717D0
            endif

		    if ( == 0)
                goto INSN_1823717D0
            endif
		    ulong local8 = 0
		    this. = local8
		else

		    if (<>1__state == 1)
		        this.<>1__state = 4294967295
		          = this.
		        System.Int32 <i>5__32 = this.<i>5__3
		    endif
            

		    if (<>1__state < )

		        [instruction error - managed method being called is null]

		        System.Type type2 = .GetType()

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		        System.Boolean boolean = type2.Equals(typeFromHandle) //(Object obj)

		        if (boolean != False)
		            this.<>1__state = 1
		        else
		            ulong local18 = 0
		        endif
                
		        return local18
		        throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__16`1
	T System.Collections.Generic.IEnumerator<T>.get_Current()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__16`1
	System.Void System.Collections.IEnumerator.Reset()
		System.NotSupportedException notSupportedException = new System.NotSupportedException()

		notSupportedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__16`1
	System.Object System.Collections.IEnumerator.get_Current()
		  = this.
		return 



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__16`1
	System.Collections.Generic.IEnumerator`1<T> System.Collections.Generic.IEnumerable<T>.GetEnumerator()

		if ( == 0xFFFFFFFFFFFFFFFE)
		    System.Object object = this.obj
		    ulong local2 = 0

		    System.Int32 currentManagedThreadId = System.Environment.CurrentManagedThreadId

		    if (object == currentManagedThreadId)
		        this.<>1__state = 0
		    else
		        ProjectM.ReflectionUtil/<GetAllProperties>d__16`1<T> enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllProperties>d__16`1<T>()
		        ulong local5 = 0

		        enumeratorInstance..ctor(local5) //(Int32 )
		    endif
            
		    System.Reflection.BindingFlags bindingFlags = this.bindingFlags
		    enumeratorInstance.<>3__obj = bindingFlags
		      = this.
		    enumeratorInstance.<properties>5__2 = constant11
		    return enumeratorInstance
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil/<GetAllProperties>d__16`1
	System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()

		base.Dispose()
		return constant4
		throw new System.NullReferenceException()


