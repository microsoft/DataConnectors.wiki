Here's a way to see a function AST -- useful for folding SelectRows and AddColumns.

> let
>     TransformRecord = (x) => Record.FromList(List.Transform(Record.FieldValues(x), FixValue), Record.FieldNames(x)),
>     FixValue = (x) => if x is record then FixRecord(x) else x,
>     FixRecord = (x) => if x[Kind] = "Constant" then FixConstant(x) else TransformRecord(x),
>     FixConstant = (x) => if x[Value] is function then [Kind="Identifier", Name=FunctionName(x)] else x,
>     FunctionName = (x) => try Record.ToTable(#shared){[Value=x]}[Name] otherwise "**unknown**",
>     MakeAst = (fn) => Text.FromBinary(Json.FromValue(TransformRecord(RowExpression.From(fn)))),
>     ConstantFolding = (tableType as type, fn as function) => let table = #table(tableType, {}) in
>         Table.AddColumn(
>             Table.View(table, [
>                 OnAddColumns = (c) => Table.FromRows(
>                     {List.Repeat({null}, Table.ColumnCount(table)) & {MakeAst(c{0}[Function])}},
>                     Table.ColumnNames(table) & {"____"})]),
>         "____",
>         fn){0}[____]
> in
>     ConstantFolding(type table [A=any, B=text], each if not [A] = [B] then 1 else 2)


