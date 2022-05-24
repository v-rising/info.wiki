Type: BindableSetting`1


	Generated Pseudocode:

	Declaring Type: ProjectM.BindableSetting`1
	System.Boolean TryGetValue(T& value)

		if ( != 0)
		      = this.

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean == False)

		        System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> fieldsWithAttribute = SlowTypeLookupForBuilds.GetFieldsWithAttribute<ProjectM.BindableSettingAttribute>(True) //(Boolean cacheResult)
		        System.Func`2<System.Reflection.FieldInfo,System.Boolean> func = new System.Func`2<System.Reflection.FieldInfo,System.Boolean>()

		        func..ctor()

		        System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> iEnumerable = System.Linq.Enumerable.Where<System.Reflection.FieldInfo>(fieldsWithAttribute, func) //(IEnumerable`1 source, Func`2 predicate)
		        System.Func`2<System.Reflection.FieldInfo,System.Boolean> func2 = new System.Func`2<System.Reflection.FieldInfo,System.Boolean>()

		        func2..ctor()

		        System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo> iEnumerable2 = System.Linq.Enumerable.Where<System.Reflection.FieldInfo>(iEnumerable, func2) //(IEnumerable`1 source, Func`2 predicate)

		        System.Reflection.FieldInfo fieldInfo = System.Linq.Enumerable.FirstOrDefault<System.Reflection.FieldInfo>(iEnumerable2) //(IEnumerable`1 source)

		        [instruction error - managed method being called is null]

		        if (fieldInfo == 0)

		            System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		            System.Type fieldType = fieldInfo.FieldType

		            System.Boolean boolean2 = typeFromHandle.Equals(fieldType) //(Object obj)

		            if (boolean2 != False)
		                  = this.

		                System.Object value = fieldInfo.GetValue(fieldType) //(Object obj)
		                local19 = value
		                value. = local19
		                return True
		            endif
                    
		            ulong local20 = 0
		            value. = local20
		        endif
                
		        ulong local21 = 0
		        value. = local21
		    endif
            
		      = this.
		    value. = Type
		    return True



	Generated Pseudocode:

	Declaring Type: ProjectM.BindableSetting`1
	System.Void .ctor()

		base..ctor()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BindableSetting`1
	System.Boolean <TryGetValue>b__1_0(System.Reflection.FieldInfo x)

		System.Type declaringType = x.DeclaringType
		  = this.

		System.Type type = x.GetType()

		System.Boolean boolean = declaringType.Equals(type) //(Object obj)
		return boolean
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BindableSetting`1
	System.Boolean <TryGetValue>b__1_1(System.Reflection.FieldInfo x)

		ProjectM.BindableSettingAttribute customAttribute = System.Reflection.CustomAttributeExtensions.GetCustomAttribute<ProjectM.BindableSettingAttribute>(x) //(MemberInfo element)
		  = this.
		System.String fieldId = customAttribute.FieldId

		[instruction error - managed method being called is null]
		return customAttribute
		throw new System.NullReferenceException()


