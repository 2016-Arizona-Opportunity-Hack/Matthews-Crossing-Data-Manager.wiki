```
{
  "actions": {
    "number": {
      "eq": "Equal To",
      "gt": "Greater Than",
      "gteq": "Greater Than Equal To",
      "lt": "Less Than",
      "lteq": "Less Than Equal To",
      "neq": "Not Equal"
    },
    "date": {
      "deq": "Date Equals",
      "dgt": "Date After",
      "dgte": "Date After and Equals",
      "dlt": "Date Before",
      "dlte": "Date Before and Equals"
    },
    "text": {
      "sw": "Starts With",
      "ew": "Ends With",
      "eq": "Equals",
      "neq": "Not Equal",
      "li": "Like (* as wildcard)"
    },
    "yesno": {
      "yeq": "Equals",
      "yneq": "Not Equal"
    },
    "select": {
      "seq": "Equals",
      "sneq": "Not Equal"
    }
  },
  "items": {
    "donors.id": {
      "label": "Donor ID",
      "type": "number",
      "sType": "integer",
      "list": true,
      "column": true,
      "table": "donors",
      "field": "`donors`.`id`"
    },
    "donors.donors_965f466338": {
      "table": "donors",
      "label": "Donor is a Company",
      "sType": "option_yesno",
      "dateType": "tinyint",
      "options": {
        "Y": "Yes",
        "N": "No"
      },
      "list": true,
      "column": true,
      "field": "`donors`.`donors_965f466338`",
      "columnName": "donors_965f466338",
      "subDisplay": false,
      "subTable": "",
      "type": "yesno"
    },
    "donors.donors_79fe2d07e8": {
      "table": "donors",
      "label": "Company \/ Organization Name",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`donors_79fe2d07e8`",
      "columnName": "donors_79fe2d07e8",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.donors_1f13985a81": {
      "table": "donors",
      "label": "Title (Prefix)",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "N\/A": "N\/A",
        "Mr.": "Mr.",
        "Mrs.": "Mrs.",
        "Ms.": "Ms.",
        "Dr.": "Dr.",
        "Prof.": "Prof.",
        "Rev.": "Rev.",
        "Hon.": "Hon.",
        "Rt. Hon.": "Rt. Hon.",
        "Gen.": "Gen.",
        "Rep.": "Rep.",
        "Sen.": "Sen."
      },
      "list": true,
      "column": true,
      "field": "`donors`.`donors_1f13985a81`",
      "columnName": "donors_1f13985a81",
      "subDisplay": false,
      "subTable": "",
      "type": "select"
    },
    "donors.firstName": {
      "table": "donors",
      "label": "First Name",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`firstName`",
      "columnName": "firstName",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.middleName": {
      "table": "donors",
      "label": "Middle Name",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`middleName`",
      "columnName": "middleName",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.lastName": {
      "table": "donors",
      "label": "Last Name",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`lastName`",
      "columnName": "lastName",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.donors_e0feeaff84": {
      "table": "donors",
      "label": "Email Address",
      "sType": "email",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`donors_e0feeaff84`",
      "columnName": "donors_e0feeaff84",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.donors_730b308554": {
      "table": "donors",
      "label": "Suffix",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "N\/A": "N\/A",
        "Jr.": "Jr.",
        "Sr.": "Sr.",
        "Esq.": "Esq.",
        "Ph.D.": "Ph.D.",
        "M.D.": "M.D.",
        "B.A.,": "B.A.,",
        "M.A.": "M.A.",
        "D.D.S.": "D.D.S.",
        "II": "II",
        "III": "III"
      },
      "list": true,
      "column": true,
      "field": "`donors`.`donors_730b308554`",
      "columnName": "donors_730b308554",
      "subDisplay": false,
      "subTable": "",
      "type": "select"
    },
    "donors.donors_c42c9d40e7": {
      "table": "donors",
      "label": "Spouse Name (First, Last)",
      "sType": "text",
      "dateType": "varchar",
      "options": {
        "First Name": "First Name",
        "Last Name": "Last Name"
      },
      "list": true,
      "column": true,
      "field": "`donors`.`donors_c42c9d40e7`",
      "columnName": "donors_c42c9d40e7",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.donors_b4d4452788": {
      "table": "donors",
      "label": "Salutation Greeting (Dear So and So)",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`donors_b4d4452788`",
      "columnName": "donors_b4d4452788",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.donors_32bb7cac8a": {
      "table": "donors",
      "label": "Nick Name",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`donors_32bb7cac8a`",
      "columnName": "donors_32bb7cac8a",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.streetAddress": {
      "table": "donors",
      "label": "Street Address",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`streetAddress`",
      "columnName": "streetAddress",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.apartment": {
      "table": "donors",
      "label": "Apartment",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`apartment`",
      "columnName": "apartment",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.city": {
      "table": "donors",
      "label": "City\/Town",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`city`",
      "columnName": "city",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.state": {
      "table": "donors",
      "label": "State\/Province",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`state`",
      "columnName": "state",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.zipCode": {
      "table": "donors",
      "label": "Zip\/Postal Code",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`zipCode`",
      "columnName": "zipCode",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.updated_at": {
      "table": "donors",
      "label": "Updated At",
      "sType": "datetime",
      "dateType": "datetime",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`updated_at`",
      "columnName": "updated_at",
      "subDisplay": false,
      "subTable": "",
      "type": "date"
    },
    "donors.created_at": {
      "table": "donors",
      "label": "Created At",
      "sType": "datetime",
      "dateType": "datetime",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`created_at`",
      "columnName": "created_at",
      "subDisplay": false,
      "subTable": "",
      "type": "date"
    },
    "donors.donors_6213775871": {
      "table": "donors",
      "label": "Primary Phone Number",
      "sType": "phone",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": false,
      "field": "`donors`.`donors_6213775871`",
      "columnName": "donors_6213775871",
      "subDisplay": false,
      "subTable": "",
      "type": "phone"
    },
    "donors.donors_b5b26b9572": {
      "table": "donors",
      "label": "Department",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`donors_b5b26b9572`",
      "columnName": "donors_b5b26b9572",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donors.donors_f64c0a6975": {
      "table": "donors",
      "label": "Secondary Phone Number",
      "sType": "phone",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": false,
      "field": "`donors`.`donors_f64c0a6975`",
      "columnName": "donors_f64c0a6975",
      "subDisplay": false,
      "subTable": "",
      "type": "phone"
    },
    "donors.donorType_id": {
      "table": "donors",
      "label": "Donor Type",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "1": "Donor",
        "2": "Vendor"
      },
      "list": true,
      "column": true,
      "field": "`donors`.`donorType_id`",
      "columnName": "donorType_id",
      "subDisplay": false,
      "subTable": "",
      "type": "select"
    },
    "donors.donors_ca3eab528a": {
      "table": "donors",
      "label": "Job Title",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donors`.`donors_ca3eab528a`",
      "columnName": "donors_ca3eab528a",
      "subDisplay": false,
      "subTable": "",
      "type": "text"
    },
    "donations.donationType_id": {
      "table": "donations",
      "label": "Donation Type",
      "sType": "select",
      "dateType": "int",
      "options": {
        "13": "Auction Buyer",
        "12": "Auction Donor",
        "3": "Cash",
        "4": "Check",
        "2": "Clothing",
        "9": "Credit Card",
        "1": "Food",
        "7": "Gift Card",
        "6": "Goods",
        "11": "In-Kind",
        "10": "Services"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donationType_id`",
      "columnName": "donationType_id",
      "subDisplay": false,
      "subTable": "",
      "type": "select"
    },
    "donations.donations_1b458b4e6a": {
      "table": "donations",
      "label": "Source of Donation",
      "sType": "radio",
      "dateType": "varchar",
      "options": {
        "Individual Donor": "Individual Donor",
        "Churches\/Places of Worship": "Churches\/Places of Worship",
        "Grants\/Foundations": "Grants\/Foundations",
        "Business\/Corporation\/Organization": "Business\/Corporation\/Organization",
        "Fundraising Events": "Fundraising Events",
        "Board of Directors": "Board of Directors",
        "Recurring Monthly Donation": "Recurring Monthly Donation",
        "NTFH Event": "NTFH Event",
        "Other Revenue": "Other Revenue"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_1b458b4e6a`",
      "columnName": "donations_1b458b4e6a",
      "subDisplay": false,
      "subTable": "",
      "type": "select",
      "donationTypes": [
        "1",
        "2",
        "3",
        "4",
        "6",
        "7",
        "9",
        "10",
        "11",
        "12",
        "13"
      ]
    },
    "donations.updated_at": {
      "table": "donations",
      "label": "Updated At",
      "sType": "datetime",
      "dateType": "datetime",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`updated_at`",
      "columnName": "updated_at",
      "subDisplay": false,
      "subTable": "",
      "type": "date"
    },
    "donations.created_at": {
      "table": "donations",
      "label": "Created At",
      "sType": "datetime",
      "dateType": "datetime",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`created_at`",
      "columnName": "created_at",
      "subDisplay": false,
      "subTable": "",
      "type": "date"
    },
    "donations.donation_at": {
      "table": "donations",
      "label": "Donated On",
      "sType": "date",
      "dateType": "date",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donation_at`",
      "columnName": "donation_at",
      "subDisplay": false,
      "subTable": "",
      "type": "date"
    },
    "donations.donations_be547d16da": {
      "table": "donations",
      "label": "Designated Fund",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "Select One": "Select One",
        "General Fund": "General Fund",
        "Building Project": "Building Project",
        "Restricted": "Restricted",
        "Reserve": "Reserve",
        "Grants": "Grants",
        "Night To Fight Hunger": "Night To Fight Hunger",
        "Fundraising Event": "Fundraising Event",
        "Tax Credit": "Tax Credit"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_be547d16da`",
      "columnName": "donations_be547d16da",
      "subDisplay": false,
      "subTable": "",
      "type": "select",
      "donationTypes": [
        "1",
        "3",
        "4",
        "7",
        "9",
        "12",
        "13"
      ]
    },
    "donations.donations_3f9a0026fb": {
      "table": "donations",
      "label": "Tax Deductible Donation",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "Select One": "Select One",
        "Ask Accountant": "Ask Accountant",
        "Yes": "Yes",
        "No": "No"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_3f9a0026fb`",
      "columnName": "donations_3f9a0026fb",
      "subDisplay": false,
      "subTable": "",
      "type": "select",
      "donationTypes": [
        "1",
        "2",
        "3",
        "4",
        "6",
        "7",
        "9",
        "10",
        "12",
        "13"
      ]
    },
    "donations.donations_41420c6893": {
      "table": "donations",
      "label": "$ Amount",
      "sType": "currency",
      "dateType": "decimal",
      "options": {
        "General Fund": "General Fund",
        "Financial Assistance Fund": "Financial Assistance Fund",
        "Building Drive Fund": "Building Drive Fund",
        "Food Pantry Fund": "Food Pantry Fund"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_41420c6893`",
      "columnName": "donations_41420c6893",
      "subDisplay": false,
      "subTable": "",
      "type": "number",
      "donationTypes": [
        "3",
        "4",
        "7",
        "9",
        "13"
      ]
    },
    "donations.donations_6092e999f4": {
      "table": "donations",
      "label": "Check Number",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_6092e999f4`",
      "columnName": "donations_6092e999f4",
      "subDisplay": false,
      "subTable": "",
      "type": "text",
      "donationTypes": [
        "4"
      ]
    },
    "donations.donations_cc3b79a3ac": {
      "table": "donations",
      "label": "Credit Card Type",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "Not Selected": "Not Selected",
        "Visa": "Visa",
        "Master Card": "Master Card",
        "Discover": "Discover",
        "American Express": "American Express",
        "Debit": "Debit"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_cc3b79a3ac`",
      "columnName": "donations_cc3b79a3ac",
      "subDisplay": false,
      "subTable": "",
      "type": "select",
      "donationTypes": [
        "9"
      ]
    },
    "donations.donations_c682fe74bc": {
      "table": "donations",
      "label": "Soft Donation",
      "sType": "option_yesno",
      "dateType": "tinyint",
      "options": {
        "Y": "Yes",
        "N": "No"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_c682fe74bc`",
      "columnName": "donations_c682fe74bc",
      "subDisplay": false,
      "subTable": "",
      "type": "yesno",
      "donationTypes": [
        "3",
        "4",
        "7",
        "9"
      ]
    },
    "donations.donations_a7cbfb7452": {
      "table": "donations",
      "label": "Soft Donation Donor Name",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_a7cbfb7452`",
      "columnName": "donations_a7cbfb7452",
      "subDisplay": false,
      "subTable": "",
      "type": "text",
      "donationTypes": [
        "3",
        "4",
        "7",
        "9"
      ]
    },
    "donations.donations_3abbac390f": {
      "table": "donations",
      "label": "Batch ID",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_3abbac390f`",
      "columnName": "donations_3abbac390f",
      "subDisplay": false,
      "subTable": "",
      "type": "text",
      "donationTypes": [
        "3",
        "4",
        "9"
      ]
    },
    "donations.donations_1704817e34": {
      "table": "donations",
      "label": "Food Item Category",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "Select One": "Select One",
        "Misc": "Misc",
        "Perishables": "Perishables",
        "Non Perishables": "Non Perishables",
        "Staples": "Staples",
        "Meats": "Meats",
        "Produce": "Produce"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_1704817e34`",
      "columnName": "donations_1704817e34",
      "subDisplay": false,
      "subTable": "",
      "type": "select",
      "donationTypes": [
        "1"
      ]
    },
    "donations.donations_0968598e1b": {
      "table": "donations",
      "label": "Name of Food Item",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_0968598e1b`",
      "columnName": "donations_0968598e1b",
      "subDisplay": false,
      "subTable": "",
      "type": "text",
      "donationTypes": [
        "1"
      ]
    },
    "donations.donations_14cb406f01": {
      "table": "donations",
      "label": "Clothing Item Category",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "Select One": "Select One",
        "Misc": "Misc",
        "Pants": "Pants",
        "Shirts": "Shirts",
        "Shoes": "Shoes",
        "Dresses": "Dresses",
        "Jackets": "Jackets",
        "Undergarments": "Undergarments",
        "Accessories": "Accessories",
        "Baby Clothing": "Baby Clothing"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_14cb406f01`",
      "columnName": "donations_14cb406f01",
      "subDisplay": false,
      "subTable": "",
      "type": "select",
      "donationTypes": [
        "2"
      ]
    },
    "donations.donations_6bc08b419a": {
      "table": "donations",
      "label": "Goods Category",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "Select One": "Select One",
        "Misc": "Misc",
        "Housewares": "Housewares",
        "Linens": "Linens",
        "Furniture": "Furniture",
        "Small Appliances": "Small Appliances",
        "Large Appliances": "Large Appliances"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_6bc08b419a`",
      "columnName": "donations_6bc08b419a",
      "subDisplay": false,
      "subTable": "",
      "type": "select",
      "donationTypes": [
        "6"
      ]
    },
    "donations.donations_b09ad16128": {
      "table": "donations",
      "label": "Quantity",
      "sType": "number",
      "dateType": "decimal",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_b09ad16128`",
      "columnName": "donations_b09ad16128",
      "subDisplay": false,
      "subTable": "",
      "type": "number",
      "donationTypes": [
        "1",
        "2",
        "6"
      ]
    },
    "donations.donations_6af401c28c": {
      "table": "donations",
      "label": "Quantity Type",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "Select One": "Select One",
        "Single Item": "Single Item",
        "Case": "Case",
        "Bushel": "Bushel"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_6af401c28c`",
      "columnName": "donations_6af401c28c",
      "subDisplay": false,
      "subTable": "",
      "type": "select",
      "donationTypes": [
        "1"
      ]
    },
    "donations.donations_f695e975c6": {
      "table": "donations",
      "label": "Weight (lbs)",
      "sType": "number",
      "dateType": "decimal",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_f695e975c6`",
      "columnName": "donations_f695e975c6",
      "subDisplay": false,
      "subTable": "",
      "type": "number",
      "donationTypes": [
        "1",
        "2",
        "6"
      ]
    },
    "donations.donations_14a9bdf34a": {
      "table": "donations",
      "label": "Mileage",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_14a9bdf34a`",
      "columnName": "donations_14a9bdf34a",
      "subDisplay": false,
      "subTable": "",
      "type": "text",
      "donationTypes": [
        "8"
      ]
    },
    "donations.donations_e0a1fae0a3": {
      "table": "donations",
      "label": "Value (approximate $)",
      "sType": "number",
      "dateType": "decimal",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_e0a1fae0a3`",
      "columnName": "donations_e0a1fae0a3",
      "subDisplay": false,
      "subTable": "",
      "type": "number",
      "donationTypes": [
        "1",
        "2",
        "6",
        "11",
        "12"
      ]
    },
    "donations.donations_8aa869cbca": {
      "table": "donations",
      "label": "Gift Card #",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_8aa869cbca`",
      "columnName": "donations_8aa869cbca",
      "subDisplay": false,
      "subTable": "",
      "type": "text",
      "donationTypes": [
        "7"
      ]
    },
    "donations.donations_25a044ed83": {
      "table": "donations",
      "label": "Gift Card Type",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "Not Selected": "Not Selected",
        "Visa": "Visa",
        "Master Card": "Master Card",
        "Discover": "Discover",
        "American Express": "American Express"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_25a044ed83`",
      "columnName": "donations_25a044ed83",
      "subDisplay": false,
      "subTable": "",
      "type": "select",
      "donationTypes": [
        "7"
      ]
    },
    "donations.donations_bda7493c96": {
      "table": "donations",
      "label": "Expiration Date",
      "sType": "date",
      "dateType": "date",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_bda7493c96`",
      "columnName": "donations_bda7493c96",
      "subDisplay": false,
      "subTable": "",
      "type": "date",
      "donationTypes": [
        "7"
      ]
    },
    "donations.donations_e0b297f1a2": {
      "table": "donations",
      "label": "Service Performed By",
      "sType": "select",
      "dateType": "varchar",
      "options": {
        "Select One": "Select One",
        "Accountant": "Accountant",
        "Architect": "Architect",
        "Carpenter": "Carpenter",
        "Contractor": "Contractor",
        "Dentist": "Dentist",
        "Doctor": "Doctor",
        "Electrician": "Electrician",
        "Guest Speaker": "Guest Speaker",
        "Handy Man": "Handy Man",
        "Lawyer": "Lawyer",
        "Lock Smith": "Lock Smith",
        "Teacher": "Teacher",
        "Plumber": "Plumber",
        "Other Professional": "Other Professional",
        "Other": "Other"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_e0b297f1a2`",
      "columnName": "donations_e0b297f1a2",
      "subDisplay": false,
      "subTable": "",
      "type": "select",
      "donationTypes": [
        "10"
      ]
    },
    "donations.donations_f8fe28e928": {
      "table": "donations",
      "label": "Service Performed",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_f8fe28e928`",
      "columnName": "donations_f8fe28e928",
      "subDisplay": false,
      "subTable": "",
      "type": "text",
      "donationTypes": [
        "10"
      ]
    },
    "donations.donations_15c93726c9": {
      "table": "donations",
      "label": "Created an Asset",
      "sType": "option_yesno",
      "dateType": "tinyint",
      "options": {
        "Y": "Yes",
        "N": "No"
      },
      "list": true,
      "column": true,
      "field": "`donations`.`donations_15c93726c9`",
      "columnName": "donations_15c93726c9",
      "subDisplay": false,
      "subTable": "",
      "type": "yesno",
      "donationTypes": [
        "10"
      ]
    },
    "donations.donations_efb28401ee": {
      "table": "donations",
      "label": "Fair Market Value of Asset $",
      "sType": "number",
      "dateType": "decimal",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_efb28401ee`",
      "columnName": "donations_efb28401ee",
      "subDisplay": false,
      "subTable": "",
      "type": "number",
      "donationTypes": [
        "10"
      ]
    },
    "donations.donations_34ed818c47": {
      "table": "donations",
      "label": "Expenses Associated with Performed Servi",
      "sType": "number",
      "dateType": "decimal",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_34ed818c47`",
      "columnName": "donations_34ed818c47",
      "subDisplay": false,
      "subTable": "",
      "type": "number",
      "donationTypes": [
        "10"
      ]
    },
    "donations.donations_142c1f8e73": {
      "table": "donations",
      "label": "Fair Market Value of Performed Services ",
      "sType": "number",
      "dateType": "decimal",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_142c1f8e73`",
      "columnName": "donations_142c1f8e73",
      "subDisplay": false,
      "subTable": "",
      "type": "number",
      "donationTypes": [
        "10"
      ]
    },
    "donations.donations_5204fdf0a9": {
      "table": "donations",
      "label": "Net Value of Service $",
      "sType": "number",
      "dateType": "decimal",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_5204fdf0a9`",
      "columnName": "donations_5204fdf0a9",
      "subDisplay": false,
      "subTable": "",
      "type": "number",
      "donationTypes": [
        "10"
      ]
    },
    "donations.donations_6058571536": {
      "table": "donations",
      "label": "Memo",
      "sType": "text",
      "dateType": "varchar",
      "options": [
        
      ],
      "list": true,
      "column": true,
      "field": "`donations`.`donations_6058571536`",
      "columnName": "donations_6058571536",
      "subDisplay": false,
      "subTable": "",
      "type": "text",
      "donationTypes": [
        "1",
        "2",
        "3",
        "4",
        "6",
        "7",
        "9",
        "10",
        "11",
        "12",
        "13"
      ]
    }
  },
  "itemSel": {
    "donors.id": "Donor ID",
    "donors.donors_965f466338": "Donor is a Company",
    "donors.donors_79fe2d07e8": "Company \/ Organization Name",
    "donors.donors_1f13985a81": "Title (Prefix)",
    "donors.firstName": "First Name",
    "donors.middleName": "Middle Name",
    "donors.lastName": "Last Name",
    "donors.donors_e0feeaff84": "Email Address",
    "donors.donors_730b308554": "Suffix",
    "donors.donors_c42c9d40e7": "Spouse Name (First, Last)",
    "donors.donors_b4d4452788": "Salutation Greeting (Dear So and So)",
    "donors.donors_32bb7cac8a": "Nick Name",
    "donors.streetAddress": "Street Address",
    "donors.apartment": "Apartment",
    "donors.city": "City\/Town",
    "donors.state": "State\/Province",
    "donors.zipCode": "Zip\/Postal Code",
    "donors.updated_at": "Updated At",
    "donors.created_at": "Created At",
    "donors.donors_b5b26b9572": "Department",
    "donors.donorType_id": "Donor Type",
    "donors.donors_ca3eab528a": "Job Title",
    "donations.donationType_id": "Donation Type",
    "donations.donations_1b458b4e6a": "Source of Donation",
    "donations.updated_at": "Updated At",
    "donations.created_at": "Created At",
    "donations.donation_at": "Donated On",
    "donations.donations_be547d16da": "Designated Fund",
    "donations.donations_3f9a0026fb": "Tax Deductible Donation",
    "donations.donations_41420c6893": "$ Amount",
    "donations.donations_6092e999f4": "Check Number",
    "donations.donations_cc3b79a3ac": "Credit Card Type",
    "donations.donations_c682fe74bc": "Soft Donation",
    "donations.donations_a7cbfb7452": "Soft Donation Donor Name",
    "donations.donations_3abbac390f": "Batch ID",
    "donations.donations_1704817e34": "Food Item Category",
    "donations.donations_0968598e1b": "Name of Food Item",
    "donations.donations_14cb406f01": "Clothing Item Category",
    "donations.donations_6bc08b419a": "Goods Category",
    "donations.donations_b09ad16128": "Quantity",
    "donations.donations_6af401c28c": "Quantity Type",
    "donations.donations_f695e975c6": "Weight (lbs)",
    "donations.donations_14a9bdf34a": "Mileage",
    "donations.donations_e0a1fae0a3": "Value (approximate $)",
    "donations.donations_8aa869cbca": "Gift Card #",
    "donations.donations_25a044ed83": "Gift Card Type",
    "donations.donations_bda7493c96": "Expiration Date",
    "donations.donations_e0b297f1a2": "Service Performed By",
    "donations.donations_f8fe28e928": "Service Performed",
    "donations.donations_15c93726c9": "Created an Asset",
    "donations.donations_efb28401ee": "Fair Market Value of Asset $",
    "donations.donations_34ed818c47": "Expenses Associated with Performed Servi",
    "donations.donations_142c1f8e73": "Fair Market Value of Performed Services ",
    "donations.donations_5204fdf0a9": "Net Value of Service $",
    "donations.donations_6058571536": "Memo"
  },
  "columns": {
    "donors.id": "Donor ID",
    "donors.donors_965f466338": "Donor is a Company",
    "donors.donors_79fe2d07e8": "Company \/ Organization Name",
    "donors.donors_1f13985a81": "Title (Prefix)",
    "donors.firstName": "First Name",
    "donors.middleName": "Middle Name",
    "donors.lastName": "Last Name",
    "donors.donors_e0feeaff84": "Email Address",
    "donors.donors_730b308554": "Suffix",
    "donors.donors_c42c9d40e7": "Spouse Name (First, Last)",
    "donors.donors_b4d4452788": "Salutation Greeting (Dear So and So)",
    "donors.donors_32bb7cac8a": "Nick Name",
    "donors.streetAddress": "Street Address",
    "donors.apartment": "Apartment",
    "donors.city": "City\/Town",
    "donors.state": "State\/Province",
    "donors.zipCode": "Zip\/Postal Code",
    "donors.updated_at": "Updated At",
    "donors.created_at": "Created At",
    "donors.donors_6213775871": "Primary Phone Number",
    "donors.donors_b5b26b9572": "Department",
    "donors.donors_f64c0a6975": "Secondary Phone Number",
    "donors.donorType_id": "Donor Type",
    "donors.donors_ca3eab528a": "Job Title",
    "donations.donationType_id": "Donation Type",
    "donations.donations_1b458b4e6a": "Source of Donation",
    "donations.updated_at": "Updated At",
    "donations.created_at": "Created At",
    "donations.donation_at": "Donated On",
    "donations.donations_be547d16da": "Designated Fund",
    "donations.donations_3f9a0026fb": "Tax Deductible Donation",
    "donations.donations_41420c6893": "$ Amount",
    "donations.donations_6092e999f4": "Check Number",
    "donations.donations_cc3b79a3ac": "Credit Card Type",
    "donations.donations_c682fe74bc": "Soft Donation",
    "donations.donations_a7cbfb7452": "Soft Donation Donor Name",
    "donations.donations_3abbac390f": "Batch ID",
    "donations.donations_1704817e34": "Food Item Category",
    "donations.donations_0968598e1b": "Name of Food Item",
    "donations.donations_14cb406f01": "Clothing Item Category",
    "donations.donations_6bc08b419a": "Goods Category",
    "donations.donations_b09ad16128": "Quantity",
    "donations.donations_6af401c28c": "Quantity Type",
    "donations.donations_f695e975c6": "Weight (lbs)",
    "donations.donations_14a9bdf34a": "Mileage",
    "donations.donations_e0a1fae0a3": "Value (approximate $)",
    "donations.donations_8aa869cbca": "Gift Card #",
    "donations.donations_25a044ed83": "Gift Card Type",
    "donations.donations_bda7493c96": "Expiration Date",
    "donations.donations_e0b297f1a2": "Service Performed By",
    "donations.donations_f8fe28e928": "Service Performed",
    "donations.donations_15c93726c9": "Created an Asset",
    "donations.donations_efb28401ee": "Fair Market Value of Asset $",
    "donations.donations_34ed818c47": "Expenses Associated with Performed Servi",
    "donations.donations_142c1f8e73": "Fair Market Value of Performed Services ",
    "donations.donations_5204fdf0a9": "Net Value of Service $",
    "donations.donations_6058571536": "Memo"
  }
}
```