# Berenike Archaeological Database

Welcome to the Berenike Project wiki! This application manages archaeological data from the Berenike excavation site on the Red Sea coast of Egypt.

## 🌐 Live Application

**URL:** https://berenike.zaw.uni-heidelberg.de

The application is hosted and maintained by the Institut für Papyrologie, Universität Heidelberg.

## 📖 About the Project

Berenike is a comprehensive database system for documenting and managing archaeological findings from the ancient port city of Berenike. The site was an important trading hub connecting the Mediterranean world with India and East Africa during the Ptolemaic and Roman periods.

### Featuresa

- **Find Management** - Comprehensive cataloging of archaeological objects with detailed metadata
- **Bucket Tracking** - Organization of finds by excavation buckets
- **Locus Documentation** - Spatial documentation of archaeological contexts
- **Trench Management** - Management of excavation areas and trenches
- **User System** - Role-based access control for collaborative work

## 🔗 Related Resources

- **GitHub Repository:** https://github.com/Edelweiss/berenike
- **Issues & Bug Reports:** https://github.com/Edelweiss/berenike/issues
- **Image Database (HeidICON):** https://heidicon.ub.uni-heidelberg.de/
- **Berenike Excavation Project:** https://berenike.pcma.uw.edu.pl/

## 👥 User Roles

The system implements three user roles:

- **ROLE_USER** - Basic access for viewing and personal profile management
- **ROLE_EDITOR** - Full editing rights for finds, buckets, loci, and trenches
- **ROLE_ADMIN** - Complete system administration including user management

## 🛠️ Technical Information

### Stack

- **Framework:** Symfony 5
- **Database:** MySQL/MariaDB
- **Frontend:** jQuery UI (Pepper Grinder theme), jqGrid
- **Authentication:** Symfony Security with bcrypt password hashing

### Key Components

- **Entities:** Find, Bucket, Locus, Excavation (Trench), User
- **ORM Mapping:** Doctrine with XML mapping files
- **Forms:** Symfony Forms with custom types
- **Templates:** Twig templating engine

## 📚 Documentation Pages

- [Installation Guide](Installation)
- [User Guide](User-Guide)
- [API Documentation](API-Documentation)
- [Development Setup](Development-Setup)
- [Database Schema](Database-Schema)

## 🤝 Contributing

Contributions are welcome! Please:

1. Check existing [issues](https://github.com/Edelweiss/berenike/issues) or create a new one
2. Fork the repository
3. Create a feature branch
4. Submit a pull request

## 📧 Contact

For questions or support, please contact:
- **Email:** papyrologie@zaw.uni-heidelberg.de
- **Institution:** Institut für Papyrologie, Universität Heidelberg

## 📄 License

See the [LICENSE](https://github.com/Edelweiss/berenike/blob/master/LICENSE) file for details.

---

*Last updated: November 2025*
