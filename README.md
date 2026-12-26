# Client Specification Odoo Module

![Odoo](https://img.shields.io/badge/Odoo-714B67?logo=odoo&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
[![License: LGPL-3](https://img.shields.io/badge/license-LGPL--3-blue)](LICENSE)

## Overview
This module extends Odoo functionality to manage a specific category of clients (wholesale clients) and their orders.

## Features
- Custom client specification management
- Requirements tracking
- Management of wholesale clients and their commands and assurances

## Installation

1. Clone the module into the Odoo addons directory:
   ```bash
   git clone https://github.com/aachraf94/odoo-clientspec-module.git /path/to/odoo/addons/clientspec
   ```
2. Update the module list in Odoo (**Apps > Update Apps List**).
3. Search for "Client Spec" and install it.

It only depends on the `base` module (Odoo 17.0+).

## Code structure

```
models.py          clients, orders and insurances
views/             forms, lists and menus
reports.xml        printable reports
security/          groups and access rights
demo.xml           demo data
```

## Support

For a question or a problem, please [open an issue](https://github.com/aachraf94/odoo-clientspec-module/issues).

## License

[LGPL-3](LICENSE), by [Achraf Abdelkebir](https://github.com/aachraf94).
