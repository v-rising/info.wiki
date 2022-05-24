Type: TrackComponentChangesSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.TrackComponentChangesSystem
	System.Void TrackComponentType(System.Type type)

		if (this._TrackingEnabled != False)
		    System.Type _ComponentToTrack = this._ComponentToTrack

		    System.Boolean boolean = type.Equals(_ComponentToTrack) //(Object obj)

		    if (boolean != False)
		        this._ComponentToTrack = 0
		        this._TrackingEnabled = False
		        return
		    endif
            
		    this._ComponentToTrack = type
		    System.Type _ComponentToTrack2 = this._ComponentToTrack
		    this._TrackingEnabled = True
		    ulong local8 = 0

		    System.Boolean boolean2 = System.Type.op_Inequality(_ComponentToTrack2, local8) //(Type left, Type right)

		    if (boolean2 != False)
		        Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[1]
		        System.Type _ComponentToTrack3 = this._ComponentToTrack

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(_ComponentToTrack3) //(Type type)
		        local10[0] = componentType

		        [instruction error - managed method being called is null]
		        this._Query = constant28
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.TrackComponentChangesSystem
	System.Void RemoveTracking()
		this._ComponentToTrack = 0
		this._TrackingEnabled = False
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TrackComponentChangesSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		if (this._TrackingEnabled != local1)
		    System.Collections.Generic.List`1<Unity.Entities.ComponentSystemBase> list = new System.Collections.Generic.List`1<Unity.Entities.ComponentSystemBase>()

		    list..ctor()
		    System.Collections.Generic.Dictionary`2<System.UInt32,Unity.Entities.ComponentSystemBase> dictionary = new System.Collections.Generic.Dictionary`2<System.UInt32,Unity.Entities.ComponentSystemBase>()

		    dictionary..ctor()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.World world = .World
		    Unity.Entities.World/NoAllocReadOnlyCollection`1<Unity.Entities.ComponentSystemBase> Systems = world.<Systems>k__BackingField

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)

		        System.UInt32 lastSystemVersion = local1.LastSystemVersion

		        if (lastSystemVersion != 0)

		            if (lastSystemVersion == 0)

		                System.UInt32 lastSystemVersion2 = local1.LastSystemVersion
		                throw new System.NullReferenceException()

		                System.UInt32 lastSystemVersion3 = local1.LastSystemVersion

		                if (lastSystemVersion3 > this._LastRunSystemVersion)

		                    list.Add(local1) //(T item)
		                endif
                        
		                local2 += 1
		                ulong local21 = 0

		                .Dispose()

		                if (constant71 != 0)
                            goto INSN_18117E9A7
                        endif

		                if (local2 == 0)
                            goto INSN_18117DEB1
                        endif
		                System.Int32 -1 = 4294967295

		                INSN_18117DEB1:
		                ulong local25 = 0

		                System.Boolean boolean2 = System.IntPtr.op_Inequality({'Type' (constant value of type Mono.Cecil.TypeReference)}, local25) //(IntPtr value1, IntPtr value2)

		                if (boolean2 != False)
                            goto INSN_18117E1F4
                        endif
		                System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		                stringBuilder..ctor()
		                System.Int64 local29 = 5
		                System.Object[] local30 = new System.Object[5]

		                Unity.Entities.World world2 = .World
		                System.String Name = world2.<Name>k__BackingField

		                if (Name == 0)
                            goto INSN_18117DF52
                        endif

		                if (world2 == 0)
                            goto INSN_18117E9B2
                        endif

		                INSN_18117DF52:
		                local30[0] = Name
		                System.Int32 _size = list._size

		                if (_size == 0)
                            goto INSN_18117DFB2
                        endif

		                if (_size == 0)
                            goto INSN_18117E9D2
                        endif

		                INSN_18117DFB2:
		                local30[1] = _size

		                if (_size == 0)
                            goto INSN_18117E004
                        endif

		                if (_size == 0)
                            goto INSN_18117E9F2
                        endif

		                INSN_18117E004:
		                local30[2] = _size

		                System.UInt32 globalSystemVersion = .GlobalSystemVersion

		                if (globalSystemVersion == 0)
                            goto INSN_18117E05C
                        endif

		                if (globalSystemVersion == 0)
                            goto INSN_18117EA12
                        endif

		                INSN_18117E05C:
		                local30[3] = globalSystemVersion

		                System.UInt32 globalSystemVersion2 = .GlobalSystemVersion
		                globalSystemVersion = globalSystemVersion2

		                if (globalSystemVersion2 == 0)
                            goto INSN_18117E0B8
                        endif

		                if (globalSystemVersion2 == 0)
                            goto INSN_18117EA32
                        endif

		                INSN_18117E0B8:
		                local30[4] = globalSystemVersion

		                System.String string = System.String.Format("{0} Systems updated this frame: {1}. GlobalSystemVersion before: {2}. GlobalSystemVersion now: {3}. Version increased by {4} this frame.", local30) //(String format, Object[] args)

		                System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)
		                System.Int64 local43 = 32
		                System.Int32 _size2 = list._size

		                if (local21 >= _size2)
                            goto INSN_18117E18C
                        endif
		                ulong local45 = 0

		                System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                T[] _items = list._items
		                 local47 = _items[local43]

		                System.String string2 = local47.ToString()

		                System.UInt32 lastSystemVersion4 = local47.LastSystemVersion

		                System.String string3 = System.String.Format("{0} - LastSystemVersion: {1}", string2, lastSystemVersion4) //(String format, Object arg0, Object arg1)

		                System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string3) //(String value)
		                local21 += 1
		                local43 += 8

		                INSN_18117E18C:

		                System.String string4 = stringBuilder.ToString()

		                UnityEngine.Debug.Log(string4) //(Object message)
		            endif
                    

		            System.UInt32 globalSystemVersion3 = base.GlobalSystemVersion
		            this._LastRunSystemVersion = globalSystemVersion3
		            return

		            INSN_18117E1F4:
		            System.Collections.Generic.Dictionary`2<System.UInt32,ProjectM.TrackComponentChangesSystem/Change> dictionary2 = new System.Collections.Generic.Dictionary`2<System.UInt32,ProjectM.TrackComponentChangesSystem/Change>()

		            dictionary2..ctor()
		            System.Int32 1 = 1
		            System.Type _ComponentToTrack = this._ComponentToTrack

		            ..ctor(_ComponentToTrack, 1) //(Type type, AccessMode accessModeType)

		            Unity.Entities.DynamicComponentTypeHandle dynamicComponentTypeHandle = .GetDynamicComponentTypeHandle()
		            System.Int32 3 = 3

		            Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> nativeArray = .CreateArchetypeChunkArray()

		            if (nativeArray <= 0)
                        goto INSN_18117E444
                    endif

		            System.UInt32 changeVersion = .GetChangeVersion()

		            if (changeVersion <= this._LastRunSystemVersion)
                        goto INSN_18117E410
                    endif

		            System.Boolean boolean3 = dictionary2.TryGetValue(changeVersion, local1) //(TKey key, TValue& value)

		            if (boolean3 != False)
                        goto INSN_18117E3C7
                    endif
		            throw new System.NullReferenceException()

		            if (local72 == 0)
                        goto INSN_18117E353
                    endif

		            Unity.Entities.ComponentSystemBase item = dictionary2.Item

		            System.String string5 = item.ToString()

		            INSN_18117E353:
		            System.UInt32 _LastRunSystemVersion = this._LastRunSystemVersion

		            System.String string6 = System.String.Format("Can't find system :( changeVersion: {0} _LastRunSystemVersion: {1}", string5, string5) //(String format, Object arg0, Object arg1)

		            INSN_18117E3C7:

		            System.Int32 chunkEntityCount = .ChunkEntityCount

		            dictionary2.set_Item()

		            INSN_18117E410:

		            System.Int32 chunkEntityCount2 = .ChunkEntityCount
		            local2 += 1
		            local2 += 32

		            INSN_18117E444:
		            System.Text.StringBuilder stringBuilder4 = new System.Text.StringBuilder()

		            stringBuilder4..ctor()
		            System.Type _ComponentToTrack2 = this._ComponentToTrack

		            System.String name = _ComponentToTrack2.Name

		            System.String string7 = System.String.Format("Changes to {0} total chunks: {1} total entities: {2}", name, local87, local88) //(String format, Object arg0, Object arg1, Object arg2)

		            System.Text.StringBuilder stringBuilder5 = stringBuilder4.AppendLine(string7) //(String value)

		            System.Collections.Generic.Dictionary`2/ValueCollection<System.UInt32,ProjectM.TrackComponentChangesSystem/Change> values = dictionary2.Values
		            System.Collections.Generic.List`1<ProjectM.TrackComponentChangesSystem/Change> list2 = new System.Collections.Generic.List`1<ProjectM.TrackComponentChangesSystem/Change>()

		            list2..ctor(values) //(IEnumerable`1 collection)
		            System.Comparison`1<ProjectM.TrackComponentChangesSystem/Change> <>9__7_0 = ProjectM.TrackComponentChangesSystem/<>c.<>9__7_0

		            if (<>9__7_0 != 0)
                        goto INSN_18117E5CE
                    endif
		            ProjectM.TrackComponentChangesSystem/<>c <>c = ProjectM.TrackComponentChangesSystem/<>c.<>9
		            System.Comparison`1<ProjectM.TrackComponentChangesSystem/Change> comparison = new System.Comparison`1<ProjectM.TrackComponentChangesSystem/Change>()

		            comparison..ctor(<>c, {'<OnUpdate>b__7_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		             += 8
		            ProjectM.TrackComponentChangesSystem/<>c.<>9 = comparison

		            INSN_18117E5CE:

		            list2.Sort(comparison) //(Comparison`1 comparison)

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()
		            T current = enumerator2.current

		            System.Boolean boolean4 = .MoveNext()

		            if (boolean4 == False)
                        goto INSN_18117E69B
                    endif

		            System.Int32 int32 = UnityEngine.Mathf.Max()

		            System.Int32 int322 = UnityEngine.Mathf.Max()

		            INSN_18117E69B:
		            local2 += 1

		            .Dispose()

		            if (local2 != 0)
                        goto INSN_18117EA82
                    endif

		            if (local2 == 0)
                        goto INSN_18117E709
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_18117E709:

		            System.String string8 = .ToString("N0") //(String format)
		            System.Int32 m_stringLength = string8.m_stringLength

		            System.String string9 = .ToString("N0") //(String format)

		            System.Int32 int323 = UnityEngine.Mathf.Max()
		            m_stringLength = int323
		            m_stringLength = int323

		            System.Int32 int324 = UnityEngine.Mathf.Max()

		            System.String string10 = .PadRight(m_stringLength) //(Int32 totalWidth)

		            System.Text.StringBuilder stringBuilder6 = stringBuilder4.Append(string10) //(String value)

		            System.String string11 = local111.PadRight(int324) //(Int32 totalWidth)

		            System.Text.StringBuilder stringBuilder7 = stringBuilder4.Append(string11) //(String value)

		            System.Text.StringBuilder stringBuilder8 = stringBuilder4.AppendLine("Systems") //(String value)

		            System.Collections.Generic.List`1/Enumerator<T> enumerator3 = .GetEnumerator()
		            T current2 = enumerator3.current

		            System.Boolean boolean5 = .MoveNext()

		            if (boolean5 == False)
                        goto INSN_18117E8F0
                    endif

		            System.String string12 = .ToString("N0") //(String format)

		            System.String string13 = string12.PadRight(m_stringLength) //(Int32 totalWidth)

		            System.String string14 = .ToString("N0") //(String format)

		            System.String string15 = string14.PadRight(int324) //(Int32 totalWidth)

		            System.Text.StringBuilder stringBuilder9 = stringBuilder4.Append(string13) //(String value)

		            System.Text.StringBuilder stringBuilder10 = stringBuilder4.Append(string15) //(String value)

		            System.Text.StringBuilder stringBuilder11 = stringBuilder4.AppendLine()

		            INSN_18117E8F0:

		            .Dispose()

		            if (local111 != 0)
                        goto INSN_18117EA98
                    endif

		            System.String string16 = stringBuilder4.ToString()

		            UnityEngine.Debug.Log(string16) //(Object message)
		            throw new System.MissingMethodException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_18117E9A7:

		            INSN_18117E9B2:

		            INSN_18117E9D2:

		            INSN_18117E9F2:

		            INSN_18117EA12:

		            INSN_18117EA32:



	Generated Pseudocode:

	Declaring Type: ProjectM.TrackComponentChangesSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.TrackComponentChangesSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


