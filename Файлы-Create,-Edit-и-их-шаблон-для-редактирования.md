## Файлы Create, Edit:

```
<div class="pane form-fields">
    @using (Html.FapBeginForm())
    {
        <div class="form-group-fields">
            @Html.AntiForgeryToken()
            @Html.EditorForModel()
        </div>
        @Html.Partial("SaveCancelButtons", "5")
    }
</div>
```

## Файлы шаблонов для редактирования:

### Сетка:
```
<div class="row">
	<div class="col-md-4">
		<div class="form-group field"></div>
	</div>
	<div class="col-md-4">
		<div class="form-group field"></div>
	</div>
	<div class="col-md-4">
		<div class="form-group field"></div>
	</div>
</div>
```
