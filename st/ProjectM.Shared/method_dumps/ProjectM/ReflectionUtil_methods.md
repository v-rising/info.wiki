Type: ReflectionUtil


	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Reflection.Assembly[] get_AllAssemblies()
		ulong local0 = 0

		System.AppDomain curDomain = System.AppDomain.getCurDomain()

		System.Reflection.Assembly[] assemblies = curDomain.GetAssemblies()
		. = assemblies
		  = .
		return constant12
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Collections.Generic.IEnumerable`1<System.Type> GetAllTypesWithAttributeAsEnumerable(System.Reflection.Assembly assembly, System.Type attribute)
		ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3()
		System.Int32 -2 = 4294967294

		enumeratorInstance..ctor(-2) //(Int32 <>1__state)
		enumeratorInstance.<>3__assembly = assembly
		enumeratorInstance.<>3__attribute = attribute
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Type[] GetAllTypesWithAttribute(System.Reflection.Assembly assembly, System.Type attribute)
		ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllTypesWithAttributeAsEnumerable>d__3()
		System.Int32 -2 = 4294967294

		enumeratorInstance..ctor(-2) //(Int32 <>1__state)
		enumeratorInstance.<>3__assembly = assembly
		enumeratorInstance.<>3__attribute = attribute

		System.Type[] typeArray = System.Linq.Enumerable.ToArray<System.Type>(enumeratorInstance) //(IEnumerable`1 source)
		return typeArray
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static T GetNestedObject(System.Object obj, System.String path)
		System.Char[] local2 = new System.Char[1]
		local2[0] = 46

		System.String[] stringArray = path.Split(local2) //(Char[] separator)
		ulong local5 = 0
		System.Int32 length = stringArray.Length

		if (local5 < length)
		    System.String string = stringArray[local5]
		    local5 += 1
		endif
        
		  = local5.

		if ( != 1)
            goto INSN_180557DE4
        endif

		INSN_180557DE4:

		if (obj == 0)
            goto INSN_180557DFC
        endif

		if (local5 == 0)
            goto INSN_180557E40
        endif

		INSN_180557DFC:
		return local5
		throw new System.NullReferenceException()

		INSN_180557E40:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static T GetFieldOrProperty(System.Object obj, System.String name, System.Reflection.BindingFlags bindingFlags)
		  = obj.
		return constant1
		System.String[] local4 = new System.String[5]
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		System.Type type = .GetType()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string = System.String.Concat(local4) //(String[] values)
		ProjectM.Exceptions.PropertyOrFieldNotFoundException propertyOrFieldNotFoundException = new ProjectM.Exceptions.PropertyOrFieldNotFoundException()

		propertyOrFieldNotFoundException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static T GetField(System.Object obj, System.String name, System.Reflection.BindingFlags bindingFlags)
		System.Int32 local3 = bindingFlags.value__

		System.Type type = obj.GetType()

		System.Reflection.FieldInfo field = type.GetField()

		[instruction error - managed method being called is null]

		if (field != 0)

		    System.Object value = field.GetValue(obj) //(Object obj)

		    if (value == 0)
		        ulong local10 = 0
		        return local10
		    endif
            

		    if (value == 0)
                goto INSN_180557CE8
            endif
		    throw new System.NullReferenceException()
		endif
        
		System.String[] local12 = new System.String[5]
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		System.Type type2 = obj.GetType()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string = System.String.Concat(local12) //(String[] values)
		ProjectM.Exceptions.FieldNotFoundException fieldNotFoundException = new ProjectM.Exceptions.FieldNotFoundException()

		fieldNotFoundException..ctor(string) //(String message)

		INSN_180557CE8:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static T GetProperty(System.Object obj, System.String name, System.Reflection.BindingFlags bindingFlags)
		System.Int32 local3 = bindingFlags.value__

		System.Type type = obj.GetType()

		System.Reflection.PropertyInfo property = type.GetProperty()
		ulong local9 = 0

		System.Boolean boolean = System.Reflection.PropertyInfo.op_Inequality(property, local9) //(PropertyInfo left, PropertyInfo right)

		if (boolean != False)

		    System.Object value = property.GetValue()

		    if (value == 0)
		        ulong local13 = 0
		        return local13
		    endif
            

		    if (value == 0)
                goto INSN_1805580B2
            endif
		    throw new System.NullReferenceException()
		endif
        
		System.String[] local15 = new System.String[5]
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		System.Type type2 = obj.GetType()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string = System.String.Concat(local15) //(String[] values)
		ProjectM.Exceptions.PropertyNotFoundException propertyNotFoundException = new ProjectM.Exceptions.PropertyNotFoundException()

		propertyNotFoundException..ctor(string) //(String message)

		INSN_1805580B2:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Void SetFieldOrProperty(System.Object obj, System.String name, T value, System.Reflection.BindingFlags bindingFlags)
		  = obj.
		return
		System.String[] local7 = new System.String[5]
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		System.Type type = .GetType()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string = System.String.Concat(local7) //(String[] values)
		ProjectM.Exceptions.PropertyOrFieldNotFoundException propertyOrFieldNotFoundException = new ProjectM.Exceptions.PropertyOrFieldNotFoundException()

		propertyOrFieldNotFoundException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Void SetField(System.Object obj, System.String name, T value, System.Reflection.BindingFlags bindingFlags)
		System.Int32 local4 = bindingFlags.value__

		System.Type type = obj.GetType()

		System.Reflection.FieldInfo field = type.GetField()

		[instruction error - managed method being called is null]

		if (field != 0)

		    field.SetValue()
		    return
		    throw new System.NullReferenceException()
		endif
        
		System.String[] local12 = new System.String[5]
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		System.Type type2 = obj.GetType()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string = System.String.Concat(local12) //(String[] values)
		ProjectM.Exceptions.FieldNotFoundException fieldNotFoundException = new ProjectM.Exceptions.FieldNotFoundException()

		fieldNotFoundException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Void SetProperty(System.Object obj, System.String name, T value, System.Reflection.BindingFlags bindingFlags)
		System.Int32 local4 = bindingFlags.value__

		System.Type type = obj.GetType()

		System.Reflection.PropertyInfo property = type.GetProperty()
		ulong local10 = 0

		System.Boolean boolean = System.Reflection.PropertyInfo.op_Inequality(property, local10) //(PropertyInfo left, PropertyInfo right)

		if (boolean != False)

		    System.Reflection.PropertyAttributes attributes = property.Attributes
		    return
		    throw new System.NullReferenceException()
		endif
        
		System.String[] local16 = new System.String[5]
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		System.Type type2 = obj.GetType()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()

		System.String string = System.String.Concat(local16) //(String[] values)
		ProjectM.Exceptions.PropertyNotFoundException propertyNotFoundException = new ProjectM.Exceptions.PropertyNotFoundException()

		propertyNotFoundException..ctor(string) //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Collections.Generic.IEnumerable`1<T> GetAllFieldsOrProperties(System.Object obj, System.Reflection.BindingFlags bindingFlags)
		System.Int32 local2 = bindingFlags.value__

		if ( == 1)
		endif
        
		  = new ()
		  = obj.
		obj. = obj
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Collections.IEnumerable GetAllFieldsOrProperties(System.Object obj, System.Reflection.BindingFlags bindingFlags)
		System.Int32 local2 = bindingFlags.value__
		ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllFieldsOrProperties>d__13()
		System.Int32 -2 = 4294967294

		enumeratorInstance..ctor(-2) //(Int32 <>1__state)
		enumeratorInstance.<>3__obj = obj
		enumeratorInstance.<>3__bindingFlags = local2
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Collections.Generic.IEnumerable`1<T> GetAllFields(System.Object obj, System.Reflection.BindingFlags bindingFlags)
		System.Int32 local2 = bindingFlags.value__

		if ( == 1)
		endif
        
		  = new ()
		  = obj.
		obj. = obj
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Collections.IEnumerable GetAllFields(System.Object obj, System.Reflection.BindingFlags bindingFlags)
		System.Int32 local2 = bindingFlags.value__
		ProjectM.ReflectionUtil/<GetAllFields>d__15 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllFields>d__15()
		System.Int32 -2 = 4294967294

		enumeratorInstance..ctor(-2) //(Int32 <>1__state)
		enumeratorInstance.<>3__obj = obj
		enumeratorInstance.<>3__bindingFlags = local2
		return enumeratorInstance
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Collections.Generic.IEnumerable`1<T> GetAllProperties(System.Object obj, System.Reflection.BindingFlags bindingFlags)
		System.Int32 local2 = bindingFlags.value__

		if ( == 1)
		endif
        
		  = new ()
		  = obj.
		obj. = obj
		return 
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ReflectionUtil
	static System.Collections.IEnumerable GetAllProperties(System.Object obj, System.Reflection.BindingFlags bindingFlags)
		System.Int32 local2 = bindingFlags.value__

		if (constant1 == 0)
		endif
        
		ProjectM.ReflectionUtil/<GetAllProperties>d__17 enumeratorInstance = new ProjectM.ReflectionUtil/<GetAllProperties>d__17()
		System.Int32 -2 = 4294967294

		enumeratorInstance..ctor(-2) //(Int32 <>1__state)
		enumeratorInstance.<>3__obj = obj
		enumeratorInstance.<>3__bindingFlags = local2
		return enumeratorInstance
		throw new System.NullReferenceException()


