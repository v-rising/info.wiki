Type: DestroyEntitiesBeforeConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyEntitiesBeforeConversionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'IDestroyECSEntityAndChildren' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		System.Int64 local5 = 1

		System.Collections.Generic.IEnumerable`1<System.Type> typesDerivedFrom = SlowTypeLookupForBuilds.GetTypesDerivedFrom(typeFromHandle, local5) //(Type type, Boolean cacheResult)

		Unity.Entities.World world = base.World

		ProjectM.GameObjectLookupConversionSystem existingSystem = world.GetExistingSystem<ProjectM.GameObjectLookupConversionSystem>()

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Component' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		if (typeFromHandle2 != 0)

		    if (local1 < local14)
		        local1 += local1

		        if (local1 == local14)
                    goto INSN_183B5F3FE
                endif
		        local1 += 1
		    endif
            
		      = typeFromHandle2.

		    System.Boolean isAssignableFrom = typeFromHandle2.IsAssignableFrom(typeFromHandle2) //(Type c)

		    if (isAssignableFrom == False)
                goto INSN_183B5F498
            endif
		    System.Int64 local17 = 2
		    Unity.Entities.ComponentType[] local18 = new Unity.Entities.ComponentType[2]

		    System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Transform' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)
		    ulong local21 = 0

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)

		    INSN_183B5F3FE:
		    local21 += local21
		    componentType += constant36
		    local18[0] = componentType

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		    local18[1] = componentType2

		    [instruction error - managed method being called is null]

		    UnityEngine.Transform[] transformArray = Unity.Entities.EntityQueryExtensionsForComponentArray.ToComponentArray<UnityEngine.Transform>()

		    if (local1 < transformArray.Length)
		        UnityEngine.Transform transform = transformArray[local1]

		        ProjectM.ConversionUtilities.DestroyEntityAndChildren(this, existingSystem, transform) //(GameObjectConversionSystem conversionSystem, GameObjectLookupConversionSystem gameObjectLookup, Transform transform)
		        local1 += 1
		    endwhile
            
		    goto INSN_183B5F580
            

		    System.String fullName = typeFromHandle2.FullName

		    System.String string = System.String.Concat("IDestroyECSEntityAndChildren is added to a non-unity-component type '", fullName, "'.") //(String str0, String str1, String str2)

		    UnityEngine.Debug.Log(string) //(Object message)
		endwhile
        
		goto INSN_183B5F594
        

		if (typeFromHandle2 == 0)
            goto INSN_183B5F533
        endif

		INSN_183B5F533:

		if (local34 != 0)
            goto INSN_183B5F59A
        endif
		return
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()

		INSN_183B5F580:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_183B5F594:
		throw new System.NullReferenceException()

		INSN_183B5F59A:



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyEntitiesBeforeConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyEntitiesBeforeConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


