# MCP 指令 ↔ CE Lua API 對照表

對照來源（皆為本倉庫 `AI_Context/` 內的單一事實來源）：

- MCP 指令：`AI_Context/MCP_Bridge_Command_Reference.md`（v12，約 180 條）
- Lua API：`AI_Context/CE_LUA_Documentation.md`

標記：

| 標記 | 意義 |
|---|---|
| ✅ | 本環境實測過 |
| 📄 | 依 `CE_LUA_Documentation.md` 文件對照，未實測 |
| ❌ | 文件未列出對應 API（需用 `evaluate_lua` 自行實作或屬橋接層專有） |

> **通用提醒**：CE Lua 物件方法的 `self` 繫結不一致，**方法優先用點號呼叫**，並在首次使用前以探針驗證，見 [點號 vs 冒號](./ce-lua-method-call-syntax.md)。

---

## 1. 連線與基礎

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `ping` | `getCEVersion()`（在 `evaluate_lua` 內探活） | 📄 |
| `get_process_info` | `process`（主模組名變數）、`getOpenedProcessID()`、`getOpenedProcessHandle()`、`enumModules()` | 📄 |
| `evaluate_lua` | 本身即 Lua 環境，直接撰寫即可 | ✅ |

## 2. 程序與執行緒

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `open_process` | `openProcess(pid)` / `openProcess("name.exe")` | 📄 |
| `get_process_list` | `getProcesslist()` → `{pid, name}` | 📄 |
| `get_processid_from_name` | `getProcesslist()` 後自行比對 | 📄 |
| `get_foreground_process` | `getForegroundWindow()` + `getWindowProcessID(hwnd)` | 📄 |
| `create_process` | `createProcess(path, parameters, debug, breakonentrypoint)` | 📄 |
| `enum_modules` | `enumModules(processid OPTIONAL)` → `{Name, Address, Size, Is64Bit, PathToFile}` | 📄 |
| `get_module_size` | `getModuleSize(modulename)` | 📄 |
| `get_thread_list` | `getThreadlist(List)`（需先建立 List 物件） | 📄 |

## 3. 記憶體讀寫

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `read_memory` | `readBytes(address, bytecount, ReturnAsTable)` | 📄 |
| `read_integer`（type 分派） | `byte`→`readByte`／`word`→`readSmallInteger`／`dword`→`readInteger`／`qword`→`readQword`／`float`→`readFloat`／`double`→`readDouble` | 📄 |
| `read_string` | `readString(address, maxlength, widechar OPTIONAL)` | 📄 |
| `read_pointer` | `readPointer(address)` | 📄 |
| `read_pointer_chain` | ❌ 無單一函式；以 `readPointer` 迴圈逐層解引用 | 📄 |
| `write_integer` | `writeByte`／`writeSmallInteger`／`writeInteger`／`writeQword`／`writeFloat`／`writeDouble` | 📄 |
| `write_memory` | `writeBytes(address, table)` | 📄 |
| `write_string` | `writeString(address, text, widechar OPTIONAL)` | 📄 |
| `copy_memory` | `copyMemory(src, size, dst OPTIONAL, method OPTIONAL)` | 📄 |
| `compare_memory` | `compareMemory(addr1, addr2, size, method)` | 📄 |
| `checksum_memory` / `md5_memory` | `md5memory(address, size)` | 📄 |
| `write_region_to_file` | `writeRegionToFile(filename, address, size)` | 📄 |
| `read_region_from_file` | `readRegionFromFile(filename, address)` | 📄 |
| `md5_file` | `md5file(path)` | 📄 |

> **寬度陷阱**：CE 的 16-bit 讀取是 `readSmallInteger`（文件列於 8-bit 的 `readShortInteger`／`readByte` 之後），且 `readSmallInteger`／`readInteger` 的第二個布林參數決定是否回傳有號數；橋接的 `read_integer(type="word")` 對應 `readSmallInteger`。

## 4. 記憶體區域與配置

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `get_memory_regions` / `enum_memory_regions_full` | `enumMemoryRegions()` | 📄 |
| `set_memory_protection` | `setMemoryProtection(address, size, {r=,w=,x=})` | 📄 |
| `get_memory_protection` | `getMemoryProtection(address)` → `{r,w,x}` | 📄 |
| `full_access` | `fullAccess(address, size)` | 📄 |
| `allocate_memory` | `allocateMemory(size, BaseAddress OPTIONAL, Protection OPTIONAL)` | 📄 |
| `free_memory` | ❌ 文件未列出（`allocateMemory` 無配對的 free 函式條目） | ❌ |

## 5. 掃描

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `scan_all` | `createMemScan(progressbar OPTIONAL)` → `memscan:firstScan(scanoption, vartype, roundingtype, input1, input2, startAddr, stopAddr, ...)` → `waitTillDone()` | 📄 |
| `next_scan` | `memscan:nextScan(scanoption, roundingtype, input1, input2, ...)` → `waitTillDone()` | 📄 |
| `get_scan_results` | `memscan:getAttachedFoundlist()`（FoundList 物件）；僅要一筆時用 `setOnlyOneResult(true)` + `getOnlyResult()` | 📄 |
| `aob_scan` | `AOBScan(aobstring, protectionflags OPTIONAL, alignmenttype OPTIONAL, alignmentparam OPTIONAL)` | 📄 |
| `aob_scan_unique` | `AOBScan(...)` 後自行檢查回傳數量 | 📄 |
| `generate_signature` | `getUniqueAOB(address)` → `AOB字串, offset` | 📄 |
| `create_persistent_scan` / `persistent_scan_*` | `memscan:saveCurrentResults(name)`、`getSavedResultList()`、`getSavedResultHandler(name)` | 📄 |
| `search_string` | ❌ 文件未列出字串搜尋（僅有 byte pattern 的 `AOBScan`） | ❌ |
| `pointer_rescan` / `analyze_pointer_access` / `validate_pointer_chains` | ❌ 橋接層專有的分析工具，Lua 無對應 | ❌ |

> 掃描類方法是**物件方法**（有 `self`），比照 `memscan:firstScan(...)` 冒號呼叫；與 `setAddress` 的規則不同，務必實測。

## 6. 模式、符號與地址

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `get_symbol_address` | `getAddress(string, local OPTIONAL)` | 📄 |
| `get_address_info` | ❌ 文件未列出「地址 → 符號名」反查（`getSymbolInfo(name)` 為正查） | ❌ |
| `get_rtti_classname` | `getRTTIClassname(address)` | 📄 |
| `register_symbol` / `unregister_symbol` | ❌ 文件未列出（可用 `autoAssemble` 的 `registersymbol` 達成） | ❌ |
| `enable_windows_symbols` | `enableWindowsSymbols()` | 📄 |
| `enable_kernel_symbols` | `enableKernelSymbols()` | 📄 |

## 7. 反組譯與組譯

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `disassemble` | `disassemble(address)` → `"address - bytes - opcode : extra"`；需結構化資料時用 `disassemble(address)`（物件版）後取 `getLastDisassembleData()` | 📄 |
| `get_instruction_info` | 先 `disassemble`，再 `getLastDisassembleData()` | 📄 |
| `assemble_instruction` | `assemble(line, address OPTIONAL, assemblePreference OPTIONAL, skipRangeCheck OPTIONAL)` | 📄 |
| `auto_assemble` | `autoAssemble(text, targetself OPTIONAL, disableInfo OPTIONAL)` | 📄 |
| `auto_assemble_check` | `autoAssembleCheck(text, enable, targetself)` | 📄 |
| `compile_c_code` | `compile(text, address OPTIONAL, targetself OPTIONAL, kernelmode OPTIONAL, nodebug OPTIONAL)` | 📄 |
| `compile_cs_code` | `compileCS(text, references, coreAssembly OPTIONAL)` | 📄 |
| `generate_api_hook_script` | `generateAPIHookScript(address, addresstojumpto, ...)` | 📄 |
| `find_function_boundaries` / `analyze_function` / `find_references` / `find_call_references` | ❌ 文件未列出對應函式 | ❌ |

## 8. 位址清單與 Cheat Table（本倉庫核心場景）

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `get_address_list` | `getAddressList()`；`al.getCount()`、`al.MemoryRecord[i]`、`r.Parent`、`r.Child[i]` | ✅ |
| `get_address_tree` | 同上單次平掃 + `r.Parent` / `r.ID` 建樹；深度裁切以 `truncated` / `[has-children]` 標記 | ✅ |
| `get_memory_record` | `getAddressList().getMemoryRecordByID(id)` 或 `getMemoryRecordByDescription(desc)` | 📄 |
| `get_memory_record_by` | 全域 `findMemoryRecords{re,text,id,parentId,offset,limit}` —— 平掃 `al.MemoryRecord[i]` + `r.Description` / `r.ID` / `r.Parent`，`string.find`（`re` 走 Lua pattern、`text` 走 `plain=true`），回傳 **MemoryRecord 物件陣列**，可經 `evaluate_lua` 直接呼叫；`cmd_` 僅做表格轉換 | ✅ |
| `get_memory_record_by_path` | 全域 `getMemoryRecordByPath(query, opts)` —— 逐步呼叫 `findMemoryRecords`（每步 `limit=1`、`parentId` 取上一步 `ID`），失敗回傳已完成的 `path`；`cmd_` 僅做表格轉換 | ✅ |
| `get_memory_record_by_index` | `getAddressList().getMemoryRecord(index)`（0-based） | 📄 |
| `create_memory_record` | `al.createMemoryRecord()` + 屬性 `Description` / `Address` / `VarType` | ✅ |
| `create_group` | `al.createMemoryRecord()` + `IsGroupHeader = true` + `Options = "[moManualExpandCollapse]"` | ✅ |
| （無對應） | `child:appendToEntry(parent)` —— **把紀錄掛到父節點底下（橋接無此能力）** | ✅ |
| `update_memory_record` | 屬性賦值：`r.Description`、`r.Address`（**點號的 `r.setAddress(...)` 亦可**）、`r.VarType`、`r.Options`、`r.Color`、`r.Collapsed` | ✅ |
| `delete_memory_record` | `memrec.destroy()` | ✅ |
| `get_memory_record_value` | `memrec.Value`（字串）、`memrec.getCurrentAddress()`、`memrec.NumericalValue` | ✅📄 |
| `set_memory_record_value` | `memrec.Value = "100"`；凍結用 `memrec.Active = true/false` | 📄 |
| `load_table` | `loadTable(filename, merge OPTIONAL)`；抑制 Lua 對話框用 `loadTable(stream, merge, ignoreluascriptdialog)` | 📄 |
| `save_table` | `saveTable(filename, protect OPTIONAL, dontDeactivateDesignerForms OPTIONAL)` | 📄 |
| `get_table_lua_script` / `set_table_lua_script` / `update_table_lua_script` | ❌ 對 .CT 的 `<LuaScript>` 區塊做磁碟級 XML 存取，屬橋接層專有 | ❌ |

`MemoryRecord` 常用屬性（`CE_LUA_Documentation.md`）：`Description`、`Address`、`VarType`、`Value`、`NumericalValue`、`Active`、`Color`、`Collapsed`、`IsGroupHeader`、`Options`、`Count`、`Child[]`、`Parent`。

## 9. 結構（Structures）

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `create_structure` | `createStructure(name)` → `structure.addToGlobalStructureList` | 📄 |
| `get_structure_by_name` / `get_structure_elements` | `getStructureElementsFromName(name)` → `{offset, name, vartype}` | 📄 |
| `add_element_to_structure` | 以結構物件的欄位 API 新增（文件在 Structure 物件章節） | 📄 |
| `export_structure_to_xml` / `delete_structure` | ❌ 文件未列出 | ❌ |
| `dissect_structure` | `dissect(base, size)` / `dissect(modulename)` | 📄 |

## 10. 中斷點與偵錯

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `set_breakpoint` / `set_data_breakpoint` | `debug_setBreakpoint(address, size OPTIONAL, trigger OPTIONAL, breakpointmethod OPTIONAL, functiontocall OPTIONAL)` | 📄 |
| `remove_breakpoint` | `debug_removeBreakpoint(address)` | 📄 |
| `list_breakpoints` / `get_breakpoint_hits` / `clear_all_breakpoints` | ❌ 文件未列出（`debug_*` 另有 `debug_getContext`／`debug_setContext`） | ❌ |
| `debug_get_context` / `debug_set_context` | `debug_getContext(extraregs OPTIONAL)` / `debug_setContext(extraregs OPTIONAL)`（寫入全域暫存器變數） | 📄 |

> 硬體斷點上限 4 個（CPU 限制）是兩側共同約束。

## 11. Lua 執行與執行緒

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `queue_to_main_thread` | `queue(function(...), ...)` | 📄 |
| `check_synchronize` | `checkSynchronize(timeout OPTIONAL)` | 📄 |
| `create_thread` | `createThread(function(Thread, ...), ...)` | 📄 |
| `get_global_variable` / `set_global_variable` | `getGlobalVariable(name)` / `setGlobalVariable(name, value)` | 📄 |
| `in_main_thread` | ❌ 文件未列出 | ❌ |

## 12. 視窗、輸入、剪貼簿、多媒體

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `find_window` | `findWindow(classname OPTIONAL, caption OPTIONAL)` | 📄 |
| `get_window_caption` | `getWindowCaption(hwnd)` | 📄 |
| `get_window_class_name` | `getWindowClassName(hwnd)` | 📄 |
| `get_window_process_id` | `getWindowProcessID(hwnd)` | 📄 |
| `send_window_message` | `sendMessage(hwnd, msg, wparam, lparam)` | 📄 |
| `show_message` | `messageDialog(text)` 或 `messageDialog(title, text, type, buttons...)` | 📄 |
| `input_query` | `inputQuery(caption, prompt, initialstring)` → 取消回傳 `nil` | 📄 |
| `show_selection_list` | ❌ 文件未列出；需 `createForm` 自建 | ❌ |
| `get_pixel` | `getPixel(x,y)`（另有 `setPixel(x,y,color)`，橋接無） | 📄 |
| `get_mouse_pos` / `set_mouse_pos` | `getMousePos()` / `setMousePos(x, y)` | 📄 |
| `key_down` / `key_up` / `do_key_press` | `keyDown(key)` / `keyUp(key)` / `doKeyPress(key)` | 📄 |
| `is_key_pressed` | ❌ 文件未列出 | ❌ |
| `get_screen_info` | `getScreenWidth()` / `getScreenHeight()` / `getScreenDPI()`（無 bpp） | 📄 |
| `read_clipboard` / `write_clipboard` | `readFromClipboard()` / `writeToClipboard(text)` | 📄 |
| `output_debug_string` | `outputDebugString(text)` | 📄 |
| `beep` | `beep()`（**無頻率／時長參數**，與 MCP 版不同） | 📄 |
| `play_sound` | `playSound(stream|tablefile, waittilldone OPTIONAL)`（吃 stream，非檔案路徑） | 📄 |
| `speak_text` | `speak(text, waittilldone OPTIONAL)` / `speak(text, flags)` | 📄 |
| `set_progress_value` | `setProgressValue(current, max)`（語意不同：current+max，非 0-100） | 📄 |
| `set_progress_state` | ❌ 文件未列出 | ❌ |

## 13. 檔案、剪貼簿與 Shell

| MCP 指令 | Lua API | 標記 |
|---|---|---|
| `file_exists` | `fileExists(path)` | 📄 |
| `delete_file` | `deleteFile(path)` | 📄 |
| `get_file_list` | `getFileList(path, searchMask OPTIONAL, SearchSubDirs OPTIONAL, DirAttrib OPTIONAL)` | 📄 |
| `get_directory_list` | `getDirectoryList(path, SearchSubDirs OPTIONAL)` | 📄 |
| `get_temp_folder` | `getTempFolder()` | 📄 |
| `get_file_version` | `getFileVersion(path)` | 📄 |
| `run_command` / `shell_execute` | ❌ 橋接層專有（受 `CE_MCP_ALLOW_SHELL=1` 閘控）；Lua 側需 `io`/`os` 且受 CE 沙箱限制 | ❌ |

## 14. Kernel / DBVM

`dbk_*`、`get_physical_address`、`start_dbvm_watch`、`map_memory` 等屬 DBK/DBVM 專區，Lua 側對應 `dbk_*` 全域函式與變數（文件第 2887 行起），需先載入 DBK 驅動；本表未逐一展開，用到時再對照 `CE_LUA_Documentation.md`。

---

## 15. 兩側使用差異（重點）

1. **錯誤回報**：MCP 統一回 `{success, error}`，有 `INVALID_PARAMS`/`NOT_FOUND` 等錯誤碼與分頁約定（`offset`/`limit`/`total`/`returned`）；Lua 一律拋例外，需自行 `pcall`，且**拋錯不會回滾已執行的變更**。
2. **呼叫語法**：MCP 只有參數呼叫；Lua 物件方法的 `self` 繫結不一致（`setAddress` 要點號、`firstScan` 用冒號），見 [點號 vs 冒號](./ce-lua-method-call-syntax.md)。
3. **批次能力**：MCP 一次一指令（建立上百筆紀錄需上百次往返）；`evaluate_lua` 可一次腳本完成建立＋搬移＋驗證，適合結構性作業。
4. **能力差集**：
   - 橋接獨有（Lua 無）：`ping`、CT 檔案的 `<LuaScript>` 存取、指標分析三件套、`run_command`／`shell_execute`。
   - Lua 獨有（MCP 無）：`appendToEntry`（搬移／掛父層）、`destroy()` 以外的物件操作、表單與 GUI 自建、執行緒與回呼註冊。
5. **跨側協作寫法**：先用 MCP 做唯讀探索與單點操作，確認結構後用 `evaluate_lua` 批次落地，最後用 MCP 的 `get_address_list` 或 Lua 遞迴做交叉驗證——見 [位址清單群組操作最佳實踐](../guides/ce-address-list-organization.md)。
