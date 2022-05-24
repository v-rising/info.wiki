Type: PerformanceSummaryElement


	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummaryElement
	System.String ToString()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()
		System.DateTime time = this.Time

		System.String string = System.String.Format("[Time] {0}", stringBuilder) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.AppendLine(string) //(String value)
		ProjectM.PerformanceSummary_IntAggregates clientFps = this.ClientFps

		System.String string2 = System.String.Format("[Client FPS] {0}", stringBuilder2) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.AppendLine(string2) //(String value)
		ProjectM.PerformanceSummary_IntAggregates serverFps = this.ServerFps

		System.String string3 = System.String.Format("[Server FPS] {0}", stringBuilder3) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.AppendLine(string3) //(String value)

		System.String string4 = System.String.Format("[Client SLS frametime ms] {0}", stringBuilder4) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.AppendLine(string4) //(String value)

		System.String string5 = System.String.Format("[Latency ms] {0}", stringBuilder5) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.AppendLine(string5) //(String value)

		System.String string6 = System.String.Format("[Network b/s sent] {0}", stringBuilder6) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.AppendLine(string6) //(String value)

		System.String string7 = System.String.Format("[Network b/s received] {0}", stringBuilder7) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.AppendLine(string7) //(String value)

		System.String string8 = System.String.Format("[Network packets/s sent] {0}", stringBuilder8) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder9 = stringBuilder.AppendLine(string8) //(String value)

		System.String string9 = System.String.Format("[Network packets/s received] {0}", stringBuilder9) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder10 = stringBuilder.AppendLine(string9) //(String value)

		System.String string10 = System.String.Format("[Network messages/s sent] {0}", stringBuilder10) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder11 = stringBuilder.AppendLine(string10) //(String value)

		System.String string11 = System.String.Format("[Network messages/s received] {0}", stringBuilder11) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder12 = stringBuilder.AppendLine(string11) //(String value)

		System.String string12 = System.String.Format("[Network messages max bytes/s sent] {0}", stringBuilder12) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder13 = stringBuilder.AppendLine(string12) //(String value)

		System.String string13 = System.String.Format("[Network messages max bytes/s received] {0}", stringBuilder13) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder14 = stringBuilder.AppendLine(string13) //(String value)

		System.String string14 = System.String.Format("[Sound CPU usage] {0} ms", stringBuilder14) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder15 = stringBuilder.AppendLine(string14) //(String value)

		System.String string15 = System.String.Format("[Sound memory usage] {0} mb", stringBuilder15) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder16 = stringBuilder.AppendLine(string15) //(String value)

		System.String string16 = System.String.Format("[Hybrid models active] {0}", stringBuilder16) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder17 = stringBuilder.AppendLine(string16) //(String value)
		System.Int32 hourOfDay = this.HourOfDay

		System.String string17 = System.String.Format("[Hour of day] {0}", hourOfDay) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder18 = stringBuilder.AppendLine(string17) //(String value)
		System.Int32 memory = this.Memory

		System.String string18 = System.String.Format("[Memory mb] Average: {0}", memory) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder19 = stringBuilder.AppendLine(string18) //(String value)
		System.Int32 clientEnabledEntities = this.ClientEnabledEntities
		System.Int32 clientDisabledEntities = this.ClientDisabledEntities
		System.Int32 clientEnabledEntities2 = this.ClientEnabledEntities

		System.String string19 = System.String.Format("[Client entity counts] Enabled: {0}, disabled: {1}, total: {2}", clientEnabledEntities, clientEnabledEntities, clientEnabledEntities) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder20 = stringBuilder.AppendLine(string19) //(String value)
		System.Int32 serverEnabledEntities = this.ServerEnabledEntities
		System.Int32 serverDisabledEntities = this.ServerDisabledEntities
		clientEnabledEntities = serverEnabledEntities
		System.Int32 serverEnabledEntities2 = this.ServerEnabledEntities
		clientEnabledEntities = serverEnabledEntities
		clientEnabledEntities = serverEnabledEntities

		System.String string20 = System.String.Format("[Server entity counts] Enabled: {0}, disabled: {1}, total: {2}", clientEnabledEntities, clientEnabledEntities, clientEnabledEntities) //(String format, Object arg0, Object arg1, Object arg2)

		System.Text.StringBuilder stringBuilder21 = stringBuilder.AppendLine(string20) //(String value)
		System.Int32 archetypeCount = this.ArchetypeCount

		System.String string21 = System.String.Format("[Archetype count] {0}", archetypeCount) //(String format, Object arg0)

		System.Text.StringBuilder stringBuilder22 = stringBuilder.AppendLine(string21) //(String value)

		System.String string22 = stringBuilder.ToString()
		return string22
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummaryElement
	static System.String GetCsvHeader()

		if (constant1 == 0)
		endif
        
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.String string = System.String.Concat("date", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(string) //(String value)

		System.String string2 = System.String.Concat("time", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.Append(string2) //(String value)

		System.String csvHeader = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("client_fps") //(String name)

		System.String string3 = System.String.Concat(csvHeader, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(string3) //(String value)

		System.String csvHeader2 = ProjectM.PerformanceSummary_FloatAggregates.GetCsvHeader("server_fps") //(String name)

		System.String string4 = System.String.Concat(csvHeader2, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.Append(string4) //(String value)

		System.String csvHeader3 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("frametime") //(String name)

		System.String string5 = System.String.Concat(csvHeader3, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.Append(string5) //(String value)

		System.String csvHeader4 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("network_latency") //(String name)

		System.String string6 = System.String.Concat(csvHeader4, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.Append(string6) //(String value)

		System.String csvHeader5 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("network_bytes_sent_per_second") //(String name)

		System.String string7 = System.String.Concat(csvHeader5, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.Append(string7) //(String value)

		System.String csvHeader6 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("network_bytes_received_per_second") //(String name)

		System.String string8 = System.String.Concat(csvHeader6, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder9 = stringBuilder.Append(string8) //(String value)

		System.String csvHeader7 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("network_packets_per_second") //(String name)

		System.String string9 = System.String.Concat(csvHeader7, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder10 = stringBuilder.Append(string9) //(String value)

		System.String csvHeader8 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("network_packets_received_per_second") //(String name)

		System.String string10 = System.String.Concat(csvHeader8, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder11 = stringBuilder.Append(string10) //(String value)

		System.String csvHeader9 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("network_messages_sent_per_second") //(String name)

		System.String string11 = System.String.Concat(csvHeader9, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder12 = stringBuilder.Append(string11) //(String value)

		System.String csvHeader10 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("network_messages_received_per_second") //(String name)

		System.String string12 = System.String.Concat(csvHeader10, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder13 = stringBuilder.Append(string12) //(String value)

		System.String csvHeader11 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("network_max_bytes_sent_per_second") //(String name)

		System.String string13 = System.String.Concat(csvHeader11, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder14 = stringBuilder.Append(string13) //(String value)

		System.String csvHeader12 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("network_max_bytes_received_per_second") //(String name)

		System.String string14 = System.String.Concat(csvHeader12, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder15 = stringBuilder.Append(string14) //(String value)

		System.String csvHeader13 = ProjectM.PerformanceSummary_FloatAggregates.GetCsvHeader("sound_cpu_per_second") //(String name)

		System.String string15 = System.String.Concat(csvHeader13, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder16 = stringBuilder.Append(string15) //(String value)

		System.String csvHeader14 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("sound_memory_per_second") //(String name)

		System.String string16 = System.String.Concat(csvHeader14, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder17 = stringBuilder.Append(string16) //(String value)

		System.String csvHeader15 = ProjectM.PerformanceSummary_IntAggregates.GetCsvHeader("hybrid_model_count") //(String name)

		System.String string17 = System.String.Concat(csvHeader15, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder18 = stringBuilder.Append(string17) //(String value)

		System.String string18 = System.String.Concat("hour_of_day", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder19 = stringBuilder.Append(string18) //(String value)

		System.String string19 = System.String.Concat("memory", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder20 = stringBuilder.Append(string19) //(String value)

		System.String string20 = System.String.Concat("client_entitycount_enabled", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder21 = stringBuilder.Append(string20) //(String value)

		System.String string21 = System.String.Concat("client_entitycount_disabled", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder22 = stringBuilder.Append(string21) //(String value)

		System.String string22 = System.String.Concat("server_entitycount_enabled", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder23 = stringBuilder.Append(string22) //(String value)

		System.String string23 = System.String.Concat("server_entitycount_disabled", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder24 = stringBuilder.Append(string23) //(String value)

		System.String string24 = System.String.Concat("archetype_count", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder25 = stringBuilder.Append(string24) //(String value)

		System.String string25 = System.String.Concat("elapsed_time", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder26 = stringBuilder.Append(string25) //(String value)

		System.String string26 = System.String.Concat("chunks", ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder27 = stringBuilder.Append(string26) //(String value)

		stringBuilder.GetObjectData()
		return constant162
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummaryElement
	System.String ToCsvRow(Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> chunkMetadatas, Unity.Entities.EntityManager entityManager)
		. = 18446744073709551614
		ulong local3 = 0
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor()

		System.String string = .ToString("MM/dd/yy") //(String format)

		System.String string2 = System.String.Concat(string, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder2 = stringBuilder.Append(string2) //(String value)

		System.String string3 = .ToString("HH:mm:ss") //(String format)

		System.String string4 = System.String.Concat(string3, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder3 = stringBuilder.Append(string4) //(String value)

		System.String csvRow = .GetCsvRow()

		System.String string5 = System.String.Concat(csvRow, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder4 = stringBuilder.Append(string5) //(String value)

		System.String csvRow2 = .GetCsvRow()

		System.String string6 = System.String.Concat(csvRow2, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder5 = stringBuilder.Append(string6) //(String value)

		System.String csvRow3 = this.GetCsvRow()

		System.String string7 = System.String.Concat(csvRow3, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder6 = stringBuilder.Append(string7) //(String value)

		System.String csvRow4 = .GetCsvRow()

		System.String string8 = System.String.Concat(csvRow4, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder7 = stringBuilder.Append(string8) //(String value)

		System.String csvRow5 = .GetCsvRow()

		System.String string9 = System.String.Concat(csvRow5, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder8 = stringBuilder.Append(string9) //(String value)

		System.String csvRow6 = .GetCsvRow()

		System.String string10 = System.String.Concat(csvRow6, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder9 = stringBuilder.Append(string10) //(String value)

		System.String csvRow7 = .GetCsvRow()

		System.String string11 = System.String.Concat(csvRow7, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder10 = stringBuilder.Append(string11) //(String value)

		System.String csvRow8 = .GetCsvRow()

		System.String string12 = System.String.Concat(csvRow8, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder11 = stringBuilder.Append(string12) //(String value)

		System.String csvRow9 = .GetCsvRow()

		System.String string13 = System.String.Concat(csvRow9, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder12 = stringBuilder.Append(string13) //(String value)

		System.String csvRow10 = .GetCsvRow()

		System.String string14 = System.String.Concat(csvRow10, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder13 = stringBuilder.Append(string14) //(String value)

		System.String csvRow11 = .GetCsvRow()

		System.String string15 = System.String.Concat(csvRow11, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder14 = stringBuilder.Append(string15) //(String value)

		System.String csvRow12 = .GetCsvRow()

		System.String string16 = System.String.Concat(csvRow12, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder15 = stringBuilder.Append(string16) //(String value)

		System.String csvRow13 = .GetCsvRow()

		System.String string17 = System.String.Concat(csvRow13, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder16 = stringBuilder.Append(string17) //(String value)

		System.String csvRow14 = .GetCsvRow()

		System.String string18 = System.String.Concat(csvRow14, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder17 = stringBuilder.Append(string18) //(String value)

		System.String csvRow15 = .GetCsvRow()

		System.String string19 = System.String.Concat(csvRow15, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder18 = stringBuilder.Append(string19) //(String value)

		System.String string20 = .ToString()

		System.String string21 = System.String.Concat(string20, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder19 = stringBuilder.Append(string21) //(String value)

		System.String string22 = .ToString()

		System.String string23 = System.String.Concat(string22, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder20 = stringBuilder.Append(string23) //(String value)

		System.String string24 = .ToString()

		System.String string25 = System.String.Concat(string24, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder21 = stringBuilder.Append(string25) //(String value)

		System.String string26 = .ToString()

		System.String string27 = System.String.Concat(string26, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder22 = stringBuilder.Append(string27) //(String value)

		System.String string28 = .ToString()

		System.String string29 = System.String.Concat(string28, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder23 = stringBuilder.Append(string29) //(String value)

		System.String string30 = .ToString()

		System.String string31 = System.String.Concat(string30, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder24 = stringBuilder.Append(string31) //(String value)

		System.String string32 = .ToString()

		System.String string33 = System.String.Concat(string32, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder25 = stringBuilder.Append(string33) //(String value)
		ulong local150 = 0

		System.Globalization.CultureInfo invariantCulture = System.Globalization.CultureInfo.InvariantCulture

		System.String string34 = .ToString(invariantCulture) //(IFormatProvider provider)

		System.String string35 = System.String.Concat(string34, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder26 = stringBuilder.Append(string35) //(String value)
		System.Collections.Generic.HashSet`1<System.String> hashSet = new System.Collections.Generic.HashSet`1<System.String>()

		hashSet..ctor()
		  = this.

		System.String chunkName = this.GetChunkName()

		System.Boolean boolean = hashSet.Add(chunkName) //(T item)

		System.String chunkName2 = this.GetChunkName()

		System.Boolean boolean2 = hashSet.Add(chunkName2) //(T item)

		System.String chunkName3 = this.GetChunkName()

		System.Boolean boolean3 = hashSet.Add(chunkName3) //(T item)
		System.Text.StringBuilder stringBuilder27 = new System.Text.StringBuilder()

		stringBuilder27..ctor()
		System.Int32 _count = hashSet._count

		System.Collections.Generic.IEnumerable`1<System.String> iEnumerable = System.Linq.Enumerable.Take<System.String>(hashSet, _count) //(IEnumerable`1 source, Int32 count)

		if (local3 < local177)
		    local3 += local3

		    if (local3 == local177)
                goto INSN_182ACD1E0
            endif
		    local3 += 1
		endif
        
		  = iEnumerable.

		if (local3 < local179)
		    local3 += local3
		    local3 += 1
		endif
        
		  = iEnumerable.

		if (iEnumerable == 0)
            goto INSN_182ACD22E
        endif

		if (local3 >= local181)
            goto INSN_182ACD19B
        endif
		local3 += local3

		if (local3 == local181)
            goto INSN_182ACD214
        endif
		local3 += 1

		INSN_182ACD19B:
		  = local3.

		System.String string36 = System.String.Concat(local3, " ") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder28 = stringBuilder27.Append(string36) //(String value)
		endwhile
    
		goto INSN_182ACD398
    
		string36 += string36
		stringBuilder28 += constant149
		string36 += string36
		stringBuilder28 += constant149

		INSN_182ACD214:
		string36 += string36
		stringBuilder28 += constant149

		INSN_182ACD22E:
		ulong local188 = 0

		if (iEnumerable == 0)
        goto INSN_182ACD2BD
    endif

		if (local188 >= local189)
        goto INSN_182ACD2A6
    endif
		local188 += local188
		local188 += 1

		INSN_182ACD2A6:
		  = local188.

		INSN_182ACD2BD:

		if (local3 != 0)
        goto INSN_182ACD39E
    endif
		iEnumerable += iEnumerable
		local188 += 312
		local188 += constant155

		System.String string37 = System.Linq.Enumerable.Last<System.String>(hashSet) //(IEnumerable`1 source)

		System.Text.StringBuilder stringBuilder29 = stringBuilder27.Append(string37) //(String value)

		System.String string38 = stringBuilder27.ToString()

		System.String string39 = System.String.Concat(string38, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder30 = stringBuilder.Append(string39) //(String value)

		stringBuilder.GetObjectData()
		return constant167
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_182ACD398:
		throw new System.NullReferenceException()

		INSN_182ACD39E:



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummaryElement
	System.String GetChunkName(Unity.Mathematics.float2 pos, Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> chunkMetadatas, Unity.Entities.EntityManager entityManager)

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		System.Boolean boolean = chunkMetadatas.TryGetValue()

		if (boolean != False)

		    ProjectM.Terrain.TerrainChunkMetadata componentData = .GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		      = componentData.
		      = componentData.

		    System.String string = .ToString()
		    return string
		endif
        
		return "InvalidChunk"



	Generated Pseudocode:

	Declaring Type: ProjectM.PerformanceSummaryElement
	static System.Void CsvAppend(System.Text.StringBuilder builder, System.String s)

		System.String string = System.String.Concat(s, ",") //(String str0, String str1)

		System.Text.StringBuilder stringBuilder = builder.Append(string) //(String value)
		return
		throw new System.NullReferenceException()


