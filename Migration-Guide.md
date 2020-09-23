## 10.0.0

* [\#9105](https://github.com/primefaces/primeng/issues/9105) Modal option removed from toast.
* [\#8611](https://github.com/primefaces/primeng/issues/8611) Responsive option deprecated from Table.
* [\#8775](https://github.com/primefaces/primeng/issues/8775) ng-content deprecated in favor of ng-template.
* [\#9094](https://github.com/primefaces/primeng/issues/9094) Migrate to PrimeOne Design Architecture.
* [\#7096](https://github.com/primefaces/primeng/issues/7096) primeng/primeng imports removed.
* label of RadioButton and Checkbox is deprecated, provide your own label instead.
* responsive property of PickList is deprecated, the component is always responsive.
* Grid CSS is removed in favor of PrimeFlex.
* MultiSelect defaultLabel is deprecated in favor of placeholder
* Slide Menu is deprecated
* Lightbox is deprecated in favor of Galleria
* Spinner is deprecated in favor of InputNumber
* p-header and p-footer are deprecated in favor or ng-template pTemplate="header or footer."

## 9.0.0

* Drop-in replacement.

## 8.0.0

* Drop-in replacement.

## 7.0.0

* Drop-in replacement.

## 6.0.1

* Schedule is updated to FullCalendar 4.0.0 as a result jQuery is no longer required for p-schedule.

## 6.0

Major changes include the new TreeTable and PrimeIcons to replace font-awesome.

* TreeTable is reimplemented from scratch and it is not backward compatible. Refer to the [TreeTable](https://www.primefaces.org/primeng/#/treetable) on getting started with the new API. If you have worked with p-table before, it is almost identical.
* _utc_ property functionality is removed from Calendar component, instead to work with utc or other timezones, use onValueChange property to convert the provided date to your preferred timezone.
* autoAlign property of Dialog is removed, visit the dynamic content section at dialog documentation for details.

### PrimeIcons
PrimeNG components now internally use PrimeIcons library, the official icons suite from PrimeTek. Previous releases depend on font-awesome, with 6.0 there is no such dependency. Visit [PrimeIcons](http://www.primefaces.org/primeng/#/icons) documentation for more information.

PrimeIcons is available at npm, run the following command to download it to your project.

```
npm install primeicons --save
```

PrimeIcons use the pi pi-{icon} syntax such as pi pi-check. A standalone icon can be displayed using an element such as i or span.

```
<i class="pi pi-check"></i>
<i class="pi pi-times"></i>
```

Using an icon on a button is simple as;

```html
<button pButton class="pi pi-check"></button>
```

**Using Font-Awesome**

Prior to 6.0, font-awesome icons were provided only with the icon name without the .fa addon such as;

```html
<button pButton class="fa-check"></button>
```

In 6.0, add .fa prefix to keep continue using font-awesome.

```html
<button pButton class="fa fa-check"></button>
```

This change also allows using any other icon library, you may also mix different libraries like PrimeIcons, FontAwesome and more.

Icons of Button and Menu components in your application need to be updated to include .fa prefix when migrating to 6.0.

